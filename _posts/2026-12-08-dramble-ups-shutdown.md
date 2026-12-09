---
title: "Dramble: the UPS finally has a job"
date: 2026-12-08T00:00:00+00:00
author: Devin Flake
layout: post
permalink: /dramble-ups-shutdown/
tags: [kubernetes, k3s, homelab, ups, nut, power, monitoring, prometheus, grafana]
ai_models:
  - "OpenCode's Big Pickle LLM"
verification: "Devin Flake reviewed this post and verified the commands and measurements against the live cluster and UPS before publishing."
---

The APC Back-UPS Pro in the rack has been there since the rebuild. It has a
small LCD that shows a percentage and a runtime estimate, and for three weeks
that is all it did: look reassuring. If mains had dropped, the UPS would have
kept the cluster alive for about twenty minutes and then let everything die at
once — five Pis, the control plane, Longhorn mid-write, and no one to tell me
until the sites went dark.

That is not a power plan. That is a delayed power cut.

![The APC Back-UPS Pro BR1000MS](/assets/images/ups/ups-front.jpg "The APC Back-UPS Pro BR1000MS: 1000 VA / 600 W, and now the cluster's power authority. (Product photo: Amazon)")

## The one thing that was not monitored

The cluster already had Prometheus, Alertmanager, Grafana, node-exporter,
kube-state-metrics, Longhorn and MetalLB metrics. It had **30 scrape targets**
and a dashboard for each layer. The UPS had none. It was the single component
whose failure made every other dashboard irrelevant, and its state was
available only by walking over and looking at the LCD.

The UPS also covers more than the cluster: `dflake-nettop`, `kube1`–`kube5`,
the managed switch and the router. Keeping the switch and router on the UPS is
what makes an orderly shutdown possible at all. The nodes can still reach each
other, the SSH fan-out still has a network, and the ntfy push still has a route
while the cluster is going down.

## The baseline, measured

NUT was installed and the UPS read over USB on 2026-12-08. On line power, with
the cluster idle:

| | |
|---|---|
| Model | APC Back-UPS Pro BR1000MS |
| Rating | 1000 VA / 600 W, pure sine wave |
| Load | 17 % of 600 W (~102 W) |
| Battery charge | 100 % |
| Estimated runtime | ~21 min at that load |
| Input voltage | 121 V (transfer at 88 V / 144 V) |
| Battery manufactured | 2021-08-03 |
| Quick self-test | `Done and passed` |

Twenty-one minutes sounds comfortable until you divide it by the number of
machines that have to stop. It is enough time — but only if the shutdown starts
early enough, and only if it is ordered.

## One USB cable, one decision point

The UPS connects to `dflake-nettop` by USB: `051d:0002`, American Power
Conversion. That one cable dictated the architecture.

I used [NUT](https://networkupstools.org/) rather than apcupsd. Ubuntu 26.04
ships NUT 2.8.4 and apcupsd 3.14.14, and NUT's `usbhid-ups` driver already knows
this model's HID report. More importantly, NUT separates the pieces cleanly:
one driver owns the device, `upsd` serves the state, and `upsmon` makes the
shutdown decision.

There is exactly **one** NUT server and exactly **one** `upsmon`, both on
`dflake-nettop`, because that is where the cable is. The five Pis do not run NUT
clients. They are halted over SSH with the same key already used for cluster
administration (`id_rsa.kube`), which means there is no second source of truth
about when to shut down, no LAN listener to secure, and no client configuration
to drift on five nodes.

![Power and shutdown topology](/assets/images/ups/ups-topology.svg "Power flows down from the UPS; the shutdown decision flows back up through one host")

`upsd` listens on `127.0.0.1:3493` only. The Prometheus exporter is a pod with
`hostNetwork: true`, pinned to the nettop, so it reads over loopback and is
scraped by node IP like node-exporter. Nothing on the LAN needs to speak NUT.

## Two minutes is not a shutdown plan

The UPS has its own idea of "low battery": roughly **two minutes** of runtime
and **10 %** charge. That is fine for one desktop. It is not fine for five
Raspberry Pis, a control plane, and a storage layer that would like its writes
to land.

NUT lets you override the device's thresholds. `ups.conf` now says:

```ini
[br1000ms]
	driver = usbhid-ups
	port = auto
	vendorid = 051d
	productid = 0002
	pollinterval = 2

	ignorelb
	override.battery.runtime.low = 600
	override.battery.charge.low = 30
```

`ignorelb` tells NUT to stop trusting the UPS's own low-battery flag and
compute it from the two overrides instead. Low battery now means **ten minutes
of estimated runtime or 30 % charge**, whichever comes first. The runtime floor
is the useful one; the charge floor is the backstop for an old battery whose
runtime estimate is optimistic.

This is a deliberate margin, not a target. If the battery collapses faster than
the estimate, the UPS will still cut output on its own. The point is that the
graceful path should already be finished by then.

## The shutdown is a script with an order

`upsmon` is the primary monitor. When NUT raises `LB`, it writes
`POWERDOWNFLAG` and runs `SHUTDOWNCMD`, which is a script rather than a single
command:

```conf
SHUTDOWNCMD "/usr/local/sbin/ups-shutdown-all.sh"
```

The script does five things:

1. Refuses to act unless `ups.status` contains `OB`, unless `--force` is given.
   A false trigger on line power should not halt the cluster.
2. Takes a `flock`, so a second trigger cannot start a parallel shutdown.
3. SSHs to `kube1`–`kube5` as `pi` and runs `sudo -n shutdown -h now`.
   `upsmon` runs as root, but the SSH key belongs to `dflake`, so the script
   drops to that user for the connections instead of copying a private key into
   `/root`.
4. Polls port 22 on each agent until they stop answering, with a 180-second
   ceiling.
5. Halts `dflake-nettop` **last**, so the API server and embedded datastore stay
   up for the whole agent shutdown.

The dry run is the part I would keep in every power plan:

```bash
sudo /usr/local/sbin/ups-shutdown-all.sh --dry-run
```

It connects to every node, runs `sudo -n true`, and reports reachability without
touching a single service. Reaching all five Pis and getting passwordless sudo
back is the failure mode that would otherwise be discovered during an outage.

## The part that has to come back

Stopping the nodes is only half the job. The other half is making sure the UPS
does not restore output into a cluster that is still half alive, and that the
machines boot again when mains returns.

The flag `upsmon` writes is on **tmpfs**:

```conf
POWERDOWNFLAG /run/nut/upsmon.powerdown
```

That is intentional. A stale flag in `/etc` would make the next ordinary reboot
look like a forced shutdown and command the UPS to cut power. On `/run`, the
flag cannot survive a reboot.

After this host stops, the systemd shutdown hook
`/usr/lib/systemd/system-shutdown/nutshutdown` checks `upsmon -K`. If the flag
is present, it runs `upsdrvctl shutdown`; the UPS is configured to cut output
about 20 seconds later. When mains returns, the UPS restores output and the
nodes cold-boot.

![The rear panel of the BR1000MS](/assets/images/ups/ups-rear.jpg "The rear panel, including the USB data port NUT reads. (Product photo: Amazon)")

That last step depends on each machine's firmware setting for **restore on AC
power loss**. The Pis boot when power returns. The `nT-A3000` nettop is the open
question: its BIOS setting cannot be read from the running OS, so it has to be
checked at boot or proven with a real outage. If it is off, a graceful shutdown
leaves the nettop off when mains returns — and with it the control plane.

## Notifications that outlive the cluster

Prometheus, Alertmanager and Grafana all run on `kube3`. They go down with the
cluster. A power alert that depends on them is a power alert you will not get.

So NUT sends its own. `upsmon` calls a `NOTIFYCMD` on `ONBATT`, `LOWBATT`,
`FSD`, `SHUTDOWN`, `ONLINE`, `NOCOMM` and `REPLBATT`, and the script posts the
event and the live battery state to the same ntfy topic Alertmanager uses. The
topic URL is read from the existing Kubernetes Secret at install time and stored
`root:nut 0640` on the nettop, so it stays out of git.

The result is two independent paths: ntfy messages from the host that owns the
UPS, and the normal Prometheus alerts while the cluster is still up. The first
one still works when the second one has lost its database.

## The dashboard and the alerts

The monitoring side is a small exporter and a lot of ordinary Prometheus:

- `druggeri/nut_exporter` 3.3.0, pinned to `dflake-nettop`, reading `upsd` over
  loopback.
- A static scrape job on `192.168.0.44:9199`.
- Nine UPS alerts: on battery for a minute, on battery for five, low battery,
  runtime under 15 minutes, charge under 40 % for an hour, replace-battery,
  load over 80 %, input voltage outside 100–135 V while on line, and the
  exporter itself down.
- A **Dramble / UPS** dashboard: power state, charge, runtime, load in watts,
  input voltage, history, active status flags and the device identity.

One exporter detail is worth knowing if you write your own queries: NUT reports
`ups.status` as a set of flags, not a number. The exporter turns each flag into
its own series, so `network_ups_tools_ups_status{flag="OB"} == 1` means "on
battery", and `flag="OL"` means "on line". Everything else — charge, runtime,
load, voltage — is a plain gauge.

## What is still unproven

Two things, and I would rather write them down than pretend the setup is
finished:

1. **The full pull-the-plug test.** Run mains down, watch `ONBATT`, let the
   cluster shut down at `LB`, confirm the UPS cuts output, restore mains, and
   confirm every node boots and Longhorn reconciles. That needs a supervised
   window, and it should not be done while `kube5`'s RAID array is rebuilding or
   Longhorn has degraded volumes.
2. **The nettop BIOS restore setting.** If it is not enabled, recovery after a
   real outage is manual. That is the difference between "the cluster came back
   by itself" and "the cluster came back after I walked over to it."

The battery is also five years old. The runtime estimate is healthy today; it is
the first number to watch, not the last. When it drops below about 15 minutes at
idle, the replacement is an **APCRBC160** — not a lower threshold.

## What I would keep

- **Define low battery from your shutdown time, not the device's.** Two minutes
  is a desktop answer to a cluster question.
- **Use one decision point.** One host owns the USB cable, the battery state and
  the shutdown order. Everything else is a target of that decision.
- **Guard the script.** A power event should not be able to halt the cluster
  when the UPS is on line, and two triggers should not race.
- **Keep the power-down flag on tmpfs.** A normal reboot must not cut UPS
  output.
- **Notify outside the thing being shut down.** The cluster cannot report its
  own power loss once its monitoring stack is off.
- **Test reachability before the outage.** The dry run found nothing, which is
  exactly what I wanted it to find.

And one small detail for anyone comparing `upsc` output to the listing: the UPS
reports itself as a **Back-UPS RS 1000MS** over HID. It is the same BR1000MS in
the product photo.

## How this was written

The NUT install, shutdown script, exporter, alerts, dashboard and measurements
were done by **Big Pickle** (model ID `opencode/big-pickle`) running in OpenCode,
with Devin Flake making the architecture and safety decisions and reviewing each
step. **Devin Flake read and verified every claim against the live cluster and
the UPS before publishing.**
