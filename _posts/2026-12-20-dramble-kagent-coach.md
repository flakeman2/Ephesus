---
title: "The coach remembers: kagent 1.0 on the Dramble"
date: 2026-12-20T00:00:00+00:00
author: Devin Flake
layout: post
permalink: /dramble-kagent-coach/
tags: [kubernetes, k3s, homelab, kagent, ai, llm, agents, a2a, raspberrypi]
ai_models:
  - "GLM-5.3 via OpenCode"
verification: "Devin Flake reviewed this post and verified every command, output, and quoted reply against the live cluster before publishing."
---

To test the activity webhook's idempotency, I posted the same run to my AI
running coach twice. The database caught the duplicate ID and returned
`{"status": "duplicate"}`, which is what the code was supposed to do. The
coach caught something better. Its review of the second copy began:

> That second entry is almost certainly the same run synced twice — it sits
> inside the first one start to finish, so I've counted one session, not two.

No deduplication logic exists in the agent. It read two activity events that
overlapped in time and reasoned about them, then carried on with the actual
coaching question. That is the moment this project stopped being an
integration test and started being a product.

The coach is a [kagent](https://kagent.dev) agent living on the Dramble — six
k3s nodes at home: four Raspberry Pi 4s, a Compute Module 4 NAS node, and an
amd64 nettop, all on v1.37.4. It has one session that never ends. Everything
the athlete says — chat messages, the 06:30 morning check-in, every activity
that arrives by webhook — lands in that single session, and kagent's session
compaction is the coach's long-term memory: every few turns, older events are
summarised into a coaching memory document that the model keeps reading. When
I told it my legs were heavy near the end of a 10km, the next morning's
check-in came back:

> Today is a rest day, plus 20 min of stretching with some extra calf care.
> Yesterday's 10km earned it — let me know if the calves feel anything but fine.

This is the build log of getting it there: a wire protocol that renamed
itself, four platform bugs that only real hardware could find, and a memory
design that had to be thrown away and rebuilt around what the agent platform
actually exposes.

![The kagent mark](/assets/images/kagent/logo-mark.png "The kagent project's mark. Image: kagent.dev, Apache-2.0.")

## What the coach is, and whose it was

I did not write this coach. [Adam Gordon Bell
did](https://github.com/adamgordonbell/kagent-coach) — it is the demo from his
KubeCon talk *"I Built an AI Running Coach"*, itself a rewrite of his earlier
Lambda version ([ai-running-coach](https://github.com/adamgordonbell/ai-running-coach),
where the entire memory mechanism was one tool call appending lines to a file
in S3). His version targeted kagent 0.10. Mine is a fork ported to kagent
1.0.1, and the split is deliberate:

- **the fork** (`flakeman2/kagent-coach`) owns the app source, the tests, and
  the image — CI runs pytest and ruff on every PR and pushes an arm64 image to
  ghcr tagged `sha-<commit>`;
- **the Dramble repo** owns the manifests, the image pin, and the runbook.

One repo per thing that changes, and a PR in each when the seam moves.

On the platform side, kagent 1.0 is a real agent runtime: CRDs for agents and
harnesses, a controller, and Agent Substrate — actors that run inside gVisor
sandboxes provisioned through a per-node agent, speaking the A2A protocol to
the outside. The coach itself is two workloads: the **agent** (the LLM, its
tools, the sandbox) and a small **coach service** I run next to it that serves
MCP tools (`get_training_state`, `plan_week`), receives the activity webhook,
and posts replies. The agent calls back into the service over MCP; the
service forwards turns to the agent over A2A. Postgres holds the activities
and the platform's session state, reached over mTLS with client certificates
projected from Kubernetes PodCertificates.

The model is a `ModelConfig`, provider-neutral: it currently points at the
OpenCode inference endpoint, with OpenRouter as the documented fallback.

![kagent's architecture](/assets/images/kagent/arch.png "kagent's architecture, as the project draws it: Kubernetes CRDs in, A2A protocol out, agents running sandboxed. Image: the kagent project (kagent-dev/kagent), Apache-2.0.")

## The wire protocol renamed itself

The port from 0.10 looked done. The A2A URL prefix had changed
(`/api/a2a/...` → `/agents/{namespace}/{name}`), 1.0 requires an
`A2A-Version: 1.0` header the old client never sent, and session context IDs
are now UUIDs of real Session objects — all handled, all verified against
source. Then I minted the session, wired its UUID into both pod specs, and
sent the first real turn:

```
$ kubectl -n coach exec deploy/coach -- coach chat "Hello coach"
coach.a2a.CoachError: a2a error: method not found
```

kagent 1.0.1 ships a2a-go v2.7.0, and it renamed the **entire JSON-RPC
surface** to mirror its gRPC binding. The old names are not deprecated
aliases; they are hard server-side errors:

| kagent 0.10 | kagent 1.0 |
|---|---|
| `message/send` | `SendMessage` |
| `"role": "user"` | `"ROLE_USER"` |
| `{"kind": "text", "text": …}` | `{"text": …}` — flat, no `kind` |
| `completed` / `input-required` | `TASK_STATE_COMPLETED` / `TASK_STATE_INPUT_REQUIRED` |
| bare Task result | wrapped in `{"task": …}` or `{"message": …}` |

I found them the honest way, one probe at a time against the live gateway:

```
method message/send                → -32601 METHOD_NOT_FOUND
method SendMessage, role "user"    → -32602 "message role cannot be unspecified"
method SendMessage, ROLE_USER,
      flat parts                   → HTTP 200 in 33 s, TASK_STATE_COMPLETED
```

That third probe returned the coach's first real reply. The client in the
fork now speaks the v1 names, and a regression test pins every request shape
so this exact drift can never silently return.

The lesson generalises: **a version header is not a port.** "Sends the
required header" was true and useless. Ports are verified against the live
server, wire shape by wire shape, or they are not verified.

## The bugs qemu cannot find

Every one of these passed under arm64 emulation on my workstation. Every one
of them died on real hardware. That is not a coincidence — it is the theme of
the whole upgrade.

- **The AppArmor signal bug** (upstream [k3s#15079]): the vendored containerd
  AppArmor profile dropped a signal permission, so anything relying on
  default AppArmor confinement (including gVisor worker startup paths) could
  stall on signal delivery. The fix is a corrected profile applied with
  `apparmor_parser -r` on every node — kernel-level, because containerd never
  replaces an already-loaded profile, no matter what the image ships. All six
  nodes carry the fixed profile now, and both install scripts install it.
- **The official postgres image cannot supervise itself here.** The gosu
  root→postgres re-exec hangs at 100% CPU without forking; `pg_ctl`
  signalling its own temporary server returns `Permission denied`; postgres
  18's new async-I/O subsystem parks forever in `epoll_wait`. The SQL engine
  itself is fine — it is specifically the image entrypoint's process
  orchestration that this runtime kills. So the manifest removes all of it:
  `postgres:17-alpine`, a one-shot init container runs `initdb` once into the
  volume, and the main container execs `postgres` as **PID 1**. Kubernetes is
  the supervisor; kubelet's SIGTERM is the postmaster's native fast-shutdown.
- **ARMv8.0 versus Graviton images:** Amazon-Linux-based images (glibc tuned
  for ARMv8.2 with the crypto extensions) die with `Fatal glibc error` on the
  Pi 4 / CM4's Cortex-A72, which is ARMv8.0. The rule this cluster now
  follows: prefer musl or static images; treat any Amazon-Linux image as
  Graviton-only.
- **psycopg refuses projected client keys:** the PodCertificate projection is
  group-readable (0640), and libpq rejects a private key with any group or
  world bits. A one-shot init container installs 0600 copies, and a reloader
  sidecar refreshes them when the projected files rotate.

The meta-rule, now written into the repo's docs: **distrust a clean
qemu-emulated test. It can pass exactly where real hardware fails.**

## The last mile

With the wire fixed, the remaining work was making the coach conversational.
The session was minted once through the controller's gRPC API and came back
`RUNTIME_STATE_READY` on the first try — which quietly closed the last
infrastructure question of the whole project: **gVisor sandboxing works on
arm64 Pi kernels**, because that state means the actor's sandbox really
provisioned through the node agent. No emulation involved.

Then all three senders, verified live:

- **chat** — a real conversation, and it remembered the previous turn's 10km
  and heavy legs without being reminded;
- **the morning check-in** — the agent called its MCP tools first
  (`get_training_state`, `plan_week`, reading and editing its own `plan.md`
  workspace), then wrote the day's message in the required under-40-words
  house style;
- **the webhook** — a 42-minute, 7.1 km run came back as a review with pace
  computed (5:55 /km), judged against the plan it had written for itself, and
  the duplicate-catch that opens this post.

## The memory, redesigned

The 0.10 version of `coach memory` printed the session's latest compaction
summary, read straight out of kagent's Postgres as JSON. In 1.0.1 that is
**structurally impossible**: the ADK-level session — tool calls and
compaction summaries included — lives in a SQLite database on the actor's
durable volume, *inside the gVisor sandbox*, and the controller's session API
exposes no event access at all. Nothing outside the actor can read it. That
is an upstream gap worth filing, and I may file it.

What the controller *does* serve is the A2A projection of every turn, over
the same gateway the senders use:

```
$ kubectl -n coach exec deploy/coach -- coach memory
session 01a294f6-…: 5 turn(s)
    1. 2026-12-20 19:47    11225 tok  Hello coach, I just finished a 10km run…
    2. 2026-12-20 20:09    18841 tok  Good morning coach. Quick update…
    3. 2026-12-20 20:09    22935 tok  [event] morning check-in, Sunday Dec 20…
    4. 2026-12-20 20:11    35729 tok  [event] activity 1 arrived: Lunch run…
    5. 2026-12-20 20:12    23002 tok  [event] activity 2 arrived: Run · 30 min…

last 3 exchange(s):
…both directions of each turn, verbatim
```

One `ListTasks` call with `includeArtifacts` returns the entire two-way
transcript — what was said, what was answered, and the token cost of every
turn. That is what `coach memory` prints now. The compaction summary itself
stays inside the actor, but the harness still compacts — interval 10,
overlap 2, and a custom summariser prompt that begins *"You maintain the
long-term coaching memory for one athlete… Rewrite the memory so it is
current."* The first summary lands after the tenth invocation. The memory
shapes the coach; the transcript shows the conversation it shaped.

## What it costs, and what is left

A turn takes 30–90 seconds on the Pis, which is fine for a coach that talks
to you a few times a day. Token counts per turn run 11k–36k so far and are
visible in the transcript — the compaction should flatten that curve right
about when the session gets interesting.

Still open, tracked in the repo's docs: the `ask_user` answer path (it fires
only when a turn parks `input-required`, and no turn has yet), the
tail-retention threshold decision, and resource sizing under sustained
traffic. And as of this week the kagent dashboard is up at
`kagent.devinflake.com`, behind the same admin password as the other tools —
so the session, the turns, and the token counts are one login away. The
internet noticed immediately: twenty-five seconds after the subdomain first
answered, a scanner had already asked it for `/terraform.tfstate`,
`/backup.zip` and `/.env.production`. The shared credential turned every one
of them away. Exposing an AI agent platform is not a decision to make
casually; the repo's docs now say exactly what the trade-off is.

The same coach has now run on three generations of substrate: Lambda glue,
kagent 0.10, and kagent 1.0 on ARM at home. Its memory went from one S3
append to a summariser the platform runs for it. The coach does not know any
of that. It just remembers my calves were heavy on Sunday, and asks.
