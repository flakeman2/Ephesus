---
title: "The coach remembers: a week of kagent on the Dramble"
date: 2026-12-20T00:00:00+00:00
author: Devin Flake
layout: post
permalink: /dramble-kagent-coach/
tags: [kubernetes, k3s, homelab, kagent, ai, llm, agents, a2a, raspberrypi]
ai_models:
  - "GLM-5.3 via OpenCode"
verification: "Devin Flake reviewed this post and verified every command, output, and quoted reply against the live cluster before publishing."
---

This week's project on the Dramble had one goal: **learn kagent**, the
Kubernetes-native agent platform, by building something real on it. Not a
hello-world agent from the docs — a thing I would actually use. I follow a
training plan, I have a watch that could post workouts somewhere, and I have
a morning when I need to know what today's session is. So the something was
an AI running coach: one agent that keeps the plan, remembers every run and
every complaint, reviews each workout as it arrives, and checks in every
morning. One conversation, running on the Pis at home.

The experiment worked, and the moment that convinced me is not any single
feature. It is this: to test the activity webhook's idempotency, I posted
the same run twice. The database caught the duplicate ID — that is just code.
The coach caught it differently:

> That second entry is almost certainly the same run synced twice — it sits
> inside the first one start to finish, so I've counted one session, not two.

No deduplication logic exists in the agent. It read two overlapping events
and reasoned about them, then carried on with the coaching question. That is
the behaviour the week was for.

This is the build log: what the coach is, where it came from, what kagent
turned out to be under the hood, and everything that broke on the way.

![The kagent mark](/assets/images/kagent/logo-mark.png "The kagent project's mark. Image: kagent.dev, Apache-2.0.")

## What the coach is

The coach is an LLM agent that lives on the Dramble — six k3s nodes at home:
four Raspberry Pi 4s, a Compute Module 4 NAS node, and an amd64 nettop, all on
v1.37.4. It has **one session that never ends**. Everything the athlete says
lands in that single session — chat messages, the 06:30 morning check-in, and
every activity that arrives by webhook — and kagent's session compaction is
the coach's long-term memory: every ten turns, a summariser rewrites a
"coaching memory" document that the model keeps reading. Tell it your legs
were heavy near the end of a 10km and the next morning's check-in comes back:

> Today is a rest day, plus 20 min of stretching with some extra calf care.
> Yesterday's 10km earned it — let me know if the calves feel anything but fine.

It also keeps its own files. The agent reads and edits a workspace — a
training `plan.md` and an `athlete.md` — through MCP tools, every write
versioned in Postgres. During testing I mentioned a half marathon in ten
weeks; it re-cut its own plan into base / specific / taper blocks and told me
which days to move. The morning check-in, the post-run review, the plan: the
coach maintains all three itself, from the same memory.

A day in the life, once the work was done: a CronJob fires `send-event
morning` at 06:30, the agent calls `get_training_state` and `plan_week`,
decides what today is, and posts its under-40-word message. A run finishes,
the watch posts JSON to `/event`, and a review comes back with pace computed
(5:55 /km), judged against the plan it wrote. In between, chat — and a
`coach memory` command that prints the whole two-way transcript so I can see
what it actually remembers.

![The coach in Telegram](/assets/images/kagent/kagent-coach-telegram.jpg "The coach talking in Telegram: everything the athlete sends goes into the one session, and every scheduled message arrives in the same chat.")

## Where it came from

Learning a platform goes faster with a known-good application to port than
with a blank page, so the experiment started from someone else's coach. [Adam
Gordon Bell](https://github.com/adamgordonbell/kagent-coach) wrote this one,
and his project has three generations worth telling, because the interesting
part is what stayed the same.

**v1** was a Lambda demo for a talk: EventBridge at 6am, a Strava webhook, one
Lambda, GPT-4o, Slack — about a dollar a month. Its entire memory mechanism
was one tool call, `save_observation(text)`, appending a line to a markdown
file in S3 that got concatenated into every future prompt. His real product,
Momentum, is bigger — DynamoDB journals, a weekly summariser, training-load
math from heart-rate streams — but the demo was deliberately the smallest
thing that coaches.

**v2** was the same coach rebuilt on kagent for a KubeCon talk: one long-lived
session, compaction as memory instead of S3 appends, the agent platform
doing what the AWS glue used to do. Written against kagent 0.10.

**v3** is my fork, and the port *was* the experiment: kagent 1.0 had just
shipped, nothing about v2 worked against it, and dragging a real application
across that break forces you through every layer of a platform — CRDs,
controller, sandbox, wire protocol, database. It would also run on ARM Pis
instead of wherever the demos run. The fork is deliberate seam-cutting: **the
fork repo owns the app source, the tests, and the image** (CI runs pytest and
ruff on every PR, pushes an arm64 build to ghcr tagged `sha-<commit>`), and
**the Dramble repo owns the manifests, the image pin, and the runbook**. One
repo per thing that changes; a PR on each side of the seam when it moves.

Same coach, three substrates. What survived every generation is the design
that matters: one conversation, everything the athlete says goes into it, and
something distills it into memory.

## What kagent is

kagent is a Kubernetes-native agent platform: Agents, Harnesses and
ModelConfigs are CRDs; a controller reconciles them; and Agent Substrate runs
each agent as an *actor* — a gVisor-sandboxed process provisioned through a
per-node daemon, reached from outside over the A2A protocol. Agents call
tools over MCP (the coach's own service is one of its tool servers, and the
loop closes: the service sends turns to the agent over A2A, the agent calls
back for tools over MCP). The model is a `ModelConfig`, provider-neutral —
ours points at the OpenCode inference endpoint, with OpenRouter as a
documented, re-sealable fallback.

![kagent's architecture](/assets/images/kagent/arch.png "kagent's architecture, as the project draws it: Kubernetes CRDs in, A2A protocol out, agents running sandboxed. Image: the kagent project (kagent-dev/kagent), Apache-2.0.")

Installing it was deliberately unglamorous: eight Argo CD Applications, one
wave at a time — CRDs, namespace prereqs, the PodCertificate infrastructure,
Postgres, the per-node atelet, Substrate itself, kagent, and finally the
coach. Three steps could not be plain Gitops and are scripts instead:
identity bootstrap (the certificates and trust bundles the whole platform
mutually authenticates with), secrets (the model API key, sealed), and the
database (roles and schemas, with every login `passwordless` — the only
authentication Postgres trusts here is the client certificate). When all
eight applications reported Synced and Healthy, the cluster had gained an
agent platform — and then the week's real work started, because everything
after "installed" broke.

## What broke

**Postgres would not stay up — five crashes before the design changed.** The
official postgres image's entrypoint orchestrates itself: gosu re-execs from
root down to the postgres user, `pg_ctl` starts a temporary server and
signals it. On this runtime, the gosu re-exec hangs at 100% CPU without
forking; `pg_ctl`'s own signalling returns `Permission denied`; and postgres
18's new async-I/O subsystem parks forever in `epoll_wait`. The SQL engine
itself never misbehaved once — only the supervision around it died. The fix
was to delete the supervision: `postgres:17-alpine`, a one-shot init
container runs `initdb` once into the volume, and the main container execs
`postgres` as **PID 1**. Kubernetes is the supervisor; kubelet's SIGTERM is
the postmaster's native fast-shutdown. Along the way the probes were
rewritten to match reality: `pg_isready` exit 2 means dead, exit 1 means
*recovering* — and crash recovery on Pi storage takes minutes, so anything
that kills a "recovering" database is itself the outage.

**A kernel bug wore a containerd costume.** The vendored containerd AppArmor
profile dropped a signal permission, and anything under default confinement
could stall on signal delivery. The ugly part: containerd never replaces an
already-loaded profile, so shipping the fix in an image does nothing — the
corrected profile had to be applied at the kernel, with `apparmor_parser`,
on all six nodes. The proper fix shipped upstream in k3s v1.37.4 (containerd
v2.3.8-k3s1), which is why the cluster took that hop at all. The vendored
profile now lives in the repo and both node-install scripts install it.

**ARMv8.0 is not ARM.** An init Job used an Amazon-Linux-based image and died
with `Fatal glibc error` before running a single command: its glibc wants
ARMv8.2 with the crypto extensions — Graviton-class — and the Pi 4 / CM4's
Cortex-A72 is ARMv8.0. The rule the repo now records: on this cluster,
prefer musl or static images; treat any Amazon-Linux image as Graviton-only.

**Python is picky about key files.** The PodCertificate projects its client
key group-readable (0640), and libpq refuses a private key with any group or
world bits. A one-shot init container now installs 0600 copies, and a
sidecar refreshes them when the projections rotate.

**And the wire protocol renamed itself.** The port from kagent 0.10 looked
done — new URL prefix, the required `A2A-Version: 1.0` header, session IDs
as UUIDs, all handled and source-verified. The first live turn failed
anyway: `a2a error: method not found`. kagent 1.0.1 ships a2a-go v2.7.0,
which renamed the entire JSON-RPC surface to mirror its gRPC binding — and the
old names are hard errors, not aliases:

| kagent 0.10 | kagent 1.0 |
|---|---|
| `message/send` | `SendMessage` |
| `"role": "user"` | `"ROLE_USER"` |
| `{"kind": "text", "text": …}` | `{"text": …}` — flat, no `kind` |
| `completed` / `input-required` | `TASK_STATE_COMPLETED` / `TASK_STATE_INPUT_REQUIRED` |
| bare Task result | wrapped in `{"task": …}` or `{"message": …}` |

I found them one probe at a time against the live gateway: `METHOD_NOT_FOUND`
on `message/send`; `"message role cannot be unspecified"` on `role: user`;
then `SendMessage` + `ROLE_USER` + flat parts → HTTP 200 in 33 seconds and
the coach's first real reply. The client speaks the v1 names now, and a
regression test pins every request shape. The lesson earned its own line in
the repo docs: **a version header is not a port.** Ports are verified
against the live server, wire shape by wire shape, or they are not verified.

**Then the memory moved somewhere I couldn't read.** The old `coach memory`
command printed the session's compaction summary straight from kagent's
Postgres. In 1.0.1 that is structurally impossible: the ADK-level session —
tool calls and compaction summaries included — lives in a SQLite database on
the actor's durable volume, *inside the gVisor sandbox*, and the
controller's session API exposes no event access at all. What the controller
does serve is the A2A projection of every turn, so `coach memory` was
rewritten around it: one `ListTasks` call with `includeArtifacts` returns
the whole two-way transcript — every user message, every reply, the token
cost of each turn. The summariser still runs every ten turns; its output
shapes the coach from inside. The transcript shows the conversation it
shaped.

Every failure above shares one property: **each one passed under qemu
emulation on my workstation before dying on real hardware.** That rule is
written down too: distrust a clean emulated test; it can pass exactly where
the Pis fail.

## The last mile

With the platform solid, making the coach conversational took a day. The
session was minted once through the controller's gRPC API and came back
`RUNTIME_STATE_READY` on the first try — which quietly closed the project's
last open infrastructure question: **gVisor sandboxing works on arm64 Pi
kernels**, because that state means an actor sandbox really provisioned on a
Pi. Then all three senders, verified live: chat that remembered the previous
turn's heavy legs; the morning check-in that called its tools and asked
about my calves; the webhook that computed pace, judged the effort against
its own plan, and caught the duplicate that opens this post.

A turn costs 30–90 seconds on the Pis and 11k–36k tokens so far — numbers
`coach memory` prints, so the compaction's effect on the curve will be
visible the day it lands. The session's idle timeout is a year, because the
default seven days would quietly lobotomise the coach every week.

And the dashboard is now public-ish: `kagent.devinflake.com`, behind the
same admin password as the rest of the tools, linked from the homepage. The
internet noticed in twenty-five seconds — a scanner asked the new subdomain
for `/terraform.tfstate`, `/backup.zip` and `/.env.production`, and the
shared credential turned every one away. Exposing an agent platform is not a
decision to make casually; the repo's docs now record exactly what the
trade-off is and what the upgrade path (real auth, OAuth) looks like.

## What is left

Small, honest things, all tracked in the repo: the `ask_user` answer path
(fires only when a turn parks `input-required`, and none has yet), the
tail-retention threshold decision, and resource sizing under sustained
traffic. The first compaction summary lands after the tenth invocation —
with a daily check-in, about a week from launch day. I'm curious what the
coach decides to remember.

The same coach has now run on three generations of substrate: Lambda glue,
kagent 0.10, and kagent 1.0 on ARM at home. Its memory went from one S3
append to a summariser the platform runs for it. The coach does not know any
of that. It just remembers my calves were heavy on Sunday, and asks.
