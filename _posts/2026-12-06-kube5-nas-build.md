---
title: "kube5: five 4 TB drives, one CM4, and a 2022 RAID array"
date: 2026-12-06T00:00:00+00:00
author: Devin Flake
layout: post
permalink: /kube5-nas-build/
tags: [kubernetes, k3s, homelab, nas, raid, mdadm, longhorn, raspberrypi]
ai_models:
  - "OpenCode's Big Pickle LLM"
verification: "Devin Flake read, verified, and ran every command against the live node before publishing."
---

The cluster had compute, ingress, monitoring and three-replica storage, but no
bulk storage and no Longhorn backup target. A single drive failure was covered;
a cluster-wide mistake was not. `kube5` is the answer: a Raspberry Pi Compute
Module 4 on an **Axzez Interceptor v1.0** carrier with five 4 TB drives, joined
as the sixth node and built to be the NAS and backup target — not another
Longhorn storage node.

This is the build log, including the part that matters more than the hardware:
the array already existed, from 2022, and it did not come back cleanly.

![The kube5 build](/assets/images/kube5/kube5-build-01.jpg "The kube5 open-frame build")

## The hardware, and the enclosure I rejected

The original plan was a RackChoice R35-6GB trayless six-bay enclosure. The
reports were bad enough to stop: CRC errors, drives dying, weak cooling, and
wear from repeatedly sliding bare drives into trayless connectors. A backplane
is a convenience until it becomes the least reliable part of the system.

So the drives are cabled **directly** to the Axzez Interceptor's onboard
JMB585 SATA controller — five SATA III ports on the CM4's PCIe lane. No
backplane, no port multiplier, no tray. The Interceptor also brings four
switched GbE ports; one is used for the node. A 750 W Corsair RM750e (2025)
powers the carrier and the five drives, which is overkill for the load but
gives clean, quiet headroom. The unit sits open-frame on a shelf with two
push-pull fans; a printed cage is planned, in PLA, with a hard rule that the
drives stay below 45 °C.

The CM4 needed one non-obvious firmware line:

```ini
# /boot/firmware/config.txt
dtoverlay=pcie-32bit-dma
```

Without 32-bit DMA, the JMB585 is not reliable on this kernel under load. The
original file is backed up next to it. The usual Pi tuning is there too:
Wi-Fi and Bluetooth off at firmware level, `arm_freq=2000`,
`over_voltage=6`, `gpu_mem=16`, and the CM4 carrier overlays
(`otg_mode=1`, `audremap`, `spi-gpio40-45`).

![Five drives, direct-connected](/assets/images/kube5/kube5-build-02.jpg "CM4 with JMB585 controller direct connected to the Toshiba N300 drives")

## Verify the drives before trusting the array

Five disks were checked before any mdadm command touched them:

| Check | Result |
|---|---|
| Link speed | 6.0 Gbps on all five |
| SMART overall | `PASSED` on all five |
| Reallocated / pending / offline-uncorrectable | 0 |
| UDMA CRC errors | 0 |
| Idle temperature | 20–21 °C |
| 50 s five-way `O_DIRECT` soak | 85.6–85.9 MB/s each (~428 MB/s total) |
| ATA errors during soak | 0 |

The soak is deliberately concurrent, because one drive at a time tells you
nothing about the shared PCIe x1 link. `dd iflag=direct` was useless here:
Ubuntu 26.04's uutils coreutils returns `IO error: Invalid input` when several
direct reads run at once. A small Python tool using a page-aligned `mmap` as the
`O_DIRECT` buffer worked and is now tracked as
`scripts/direct-io-soak.py`.

## Joining the cluster without giving it the boot flash

`kube5` joins exactly like the Pi 4 agents, with `install-agent.sh` and the
current token. It registers a Longhorn disk automatically at
`/var/lib/longhorn` — on the **USB boot flash**. That is exactly the wrong place
for replicas.

Both the node and that disk get `allowScheduling: false`, and the disk is tagged
`usb-boot` so it cannot be mistaken for capacity later. The result: `kube5`
runs Longhorn's instance-manager and CSI components, but holds **zero replicas**.
The five volumes stayed healthy and the other four Pi nodes kept all 15
replicas.

The five-drive RAID array is not a Longhorn disk either. It is for NAS data and
the backup target. Keeping those roles separate is the whole design.

## The array already existed

The drives arrived with an array on them: `md127`, created 2022-05-21 as
`rpi-nas:0`, RAID5, 5 × 4 TB, 512 KiB chunk, ext4, 336 GB used. It had been
inactive, and all five members showed as spares. Nothing assembled it at boot.

`mdadm --examine` told the real story:

| Role | Device | Events | Last update | Array state |
|---|---|---|---|---|
| 4 | `sda1` | 7757 | 2022-09-07 | `AA.AA` |
| 3 | `sdc1` | 7757 | 2022-09-07 | `AA.AA` |
| 1 | `sdd1` | 7757 | 2022-09-07 | `AA.AA` |
| 0 | `sdb1` | **7648** | 2022-08-07 | `AA.AA` |
| 2 | `sde1` | 7641 | 2022-06-05 | `AAAAA` |

The newest coherent state is four members at event 7757, with role 2 already
marked missing. Role 0 is a generation behind; role 2 is older still.

The first pass was strictly read-only. I stopped the inactive container, saved
the `--examine` output, copied the first 16 MiB of every member as metadata
insurance, and force-assembled only the four members that shared the newest
state:

```bash
sudo mdadm --assemble --readonly --force --run /dev/md127 \
  /dev/sdb1 /dev/sdd1 /dev/sdc1 /dev/sda1
sudo mount -o ro,noload /dev/md127 /mnt/recovery
```

It came up degraded 4/5 with **no resync**. `noload` skips ext4 journal replay,
so the mount cannot write. A full traversal produced zero read errors.

Inside: 336 GB of 2022-era data — 106 GB of Ubuntu `Downloads`, 96 GB of a
Google Drive mirror, 52 GB of RetroPie ROMs, 27 GB of a personal backup, 14 GB
of an old Amazon Music library, and a crontab for a Leela/MySQL setup. The kind
of data that is mostly replaceable, with a few pieces that are not.

![The full node in place](/assets/images/kube5/kube5-build-03.jpg "kube5 on the shelf with its power supply and cooling")

## The caveat that made the decision

`sdb1` was at event 7648 while the array was at 7757, and the kernel said so:

```
md127: bitmap file is out of date (7648 < 7757) -- forcing full recovery
```

This recovery is **best-effort, not bit-perfect**. Chunks written between those
events that live on role 0 can be stale, and no read error will announce it.
The question was what to do next: copy off the personal set and recreate the
array, or keep the array and make it redundant again.

I chose to keep it and run the full recovery, knowing it does **not** repair
those blocks. A rebuild recomputes parity around whatever is on the four current
members; it makes the array tolerant of a drive loss again, not correct.

The commands are short, and one flag matters:

```bash
sudo mdadm --assemble --force --run /dev/md127 \
  /dev/sdb1 /dev/sdd1 /dev/sdc1 /dev/sda1
sudo mdadm --readwrite /dev/md127          # it comes up auto-read-only

# `repair` is a no-op on a degraded array. Add role 2 as a spare to rebuild.
sudo mdadm --add /dev/md127 /dev/sde1
```

Use `--add`, **not** `--re-add`. `--re-add` would trust role 2's 2022 bitmap and
could expose stale chunks. `--add` forces a full rebuild from the current four
members.

The rebuild started CPU-bound: one `md127_raid5` thread pegged at 100%, ~67
MB/s. Raising the small-system defaults helped:

```bash
echo 8192 | sudo tee /sys/block/md127/md/stripe_cache_size
echo 3    | sudo tee /sys/block/md127/md/group_thread_cnt
```

That moved it to ~74–77 MB/s, now I/O-bound near the controller's practical
limit. The full pass reads about 16 TB and writes about 4 TB — roughly 14 hours.
The array stays unmounted while it runs.

## Watching a 14-hour rebuild

Nobody should watch `cat /proc/mdstat` for 14 hours. A small systemd service
checks every five minutes and pushes ntfy alerts to the same topic Alertmanager
uses:

- rebuild, resync, reshape, check and repair progress, speed and ETA;
- a stall warning after fifteen minutes without movement;
- a degraded array, missing members, or a member marked `faulty`;
- SMART health and the pending, offline-uncorrectable, reallocated and CRC
  counters on every member drive;
- 45 °C on any drive, clearing at 42 °C so a drive at the limit does not flap.

Each problem is sent once, re-sent only after six hours or when its detail
changes, and closed with one "alert cleared" notification. The topic URL lives
in a root-only file copied from the Alertmanager secret.

```
2026-12-06T16:06:25-07:00 action=recover progress=13% done=1036602808/7813770240 speed=66MiB/s eta=13h 55m stall=0
```

The first version exited when the array went idle. This one keeps running: a
drive that fails a month after the rebuild should page, not wait for someone to
read `/proc/mdstat`.

`scripts/kube5-drive-health.sh` still prints the serial map, SMART health,
temperatures, non-zero error counters and md state in one read-only pass.

One small cleanup along the way: the Ubuntu image ships `ModemManager` enabled
and running on every node, with no WWAN hardware anywhere. It is now stopped,
disabled and masked on `kube1`–`kube5`; the mask also blocks its D-Bus
activation file.

## What comes next

The rebuild is the beginning, not the finish line. Still to do:

1. full five-device `repair`/`check` after the rebuild;
2. `fsck -f` — the ext4 journal from 2022 has never been replayed;
3. mount read-write, verify the 336 GB, then create `/srv/nas`;
4. export it over NFSv4.1 on the LAN only;
5. point Longhorn's `BackupTarget` at `nfs://kube5/...` and add recurring
   snapshot + backup jobs;
6. persist the array: an `ARRAY` line in `mdadm.conf`, an `/etc/fstab` entry
   with `nofail`, and the tuning values;
7. add drive-health alerts, and keep an offsite copy of anything
   irreplaceable.

RAID5 tolerates one drive. It does not tolerate a lost power supply, a lost
carrier, or a house. The array makes the cluster recoverable; the offsite copy
makes the data recoverable.

## What I would keep

- **Inspect read-only first.** `--assemble --readonly` plus
  `mount -o ro,noload` cannot write, so the first pass cannot make things worse.
- **Read the events, not just the state.** All five members said `clean`; only
  the event counts showed which one was stale.
- **A rebuild is not a repair.** It restores redundancy, not correctness.
- **Keep storage roles separate.** Longhorn replicas on the Pi SSDs, bulk data
  on the RAID5, and the boot flash on neither.
- **Verify the drives before the array.** The O_DIRECT soak found no errors and
  set the throughput expectation; it also proved the controller was stable
  before a 14-hour rebuild depended on it.

## How this was written

The build, recovery commands and measurements were done by **Big Pickle**
(model ID `opencode/big-pickle`) running in OpenCode, with Devin Flake making
the hardware and recovery decisions and approving each step. **Devin Flake read
and verified every claim against the live node and the repository before
publishing.**
