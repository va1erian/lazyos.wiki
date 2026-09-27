<html>
<body>
<!--StartFragment--><html><head></head><body><h1>LazyOS Platform Plan — a Messenger-native personal OS</h1>
<p><strong>One line:</strong> LazyOS is a small x86_64 kernel whose system fabric is <strong>Messenger</strong> —
a kernel-mediated, capability-based RPC and pub/sub layer — on top of which
per-session services, a GPU-less windowed GUI (XUI on tiny-skia), a classic
desktop shell, and local/LAN networking are built, with <strong>friendliness,
transparency, and capability-based security</strong> as first-class properties.</p>
<p>This document is the master plan. The fabric is specified separately in
<a href="https://github.com/va1erian/lazyos/wiki/Messenger"><code>messenger.md</code></a>; the trust
and permission rules in
<a href="https://github.com/va1erian/lazyos/wiki/Security-Model"><code>security-model.md</code></a>.
Existing focused plans remain valid:
<a href="https://github.com/va1erian/lazyos/wiki/Linux-ABI-Plan"><code>linux-abi-plan.md</code></a>,
<a href="https://github.com/va1erian/lazyos/wiki/Rust-std-on-LazyOS"><code>rust-std.md</code></a>,
<a href="https://github.com/va1erian/lazyos/wiki/Xui-on-LazyOS"><code>xui-plan.md</code></a>,
<a href="https://github.com/va1erian/lazyos/wiki/Dyon-on-LazyOS"><code>dyon-feasibility.md</code></a>.</p>
<blockquote>
<p><strong>Scope note (this revision):</strong> LazyOS targets <strong>personal use and play in a
VM, not production, not adversarial security, not concurrent real users.</strong>
The architecture keeps its interesting properties — capabilities, a single
unified IPC fabric, honest observability — but drops the rigor that only
matters at server/production scale (hardening, quotas, red-teaming, crash
forensics, SMP). Cut ideas are not abandoned; they're parked in
<a href="https://claude.ai/chat/0edb44d6-d098-41e9-972f-c6a294a17988#8-phase-2--parked-ideas">§8 Phase 2 ideas</a> so the door stays open without
bloating the plan that actually needs to ship. History of the original,
production-scoped plan is preserved in this page's revision history.</p>
</blockquote>
<hr>
<h2>1. Principles</h2>
<ol>
<li><strong>Capability-first.</strong> No ambient authority. Code can only reach a resource if
it holds a handle for it (a file, a service object, a topic, a device).</li>
<li><strong>Async-native, sync as sugar.</strong> One execution model underneath (queues,
transactions, topics); a blocking <code>call()</code> is a convenience wrapper.</li>
<li><strong>Observable by construction.</strong> Every service exposes introspection, metrics,
and health <em>through Messenger itself</em>; there is no "private" side channel.
This is cheap to keep and it's your debugger — don't cut it.</li>
<li><strong>Friendly failures.</strong> Errors carry a code, a human explanation, a hint, and a
docs link. The OS explains <em>why</em> something was denied and <em>how</em> to proceed.</li>
<li><strong>Small kernel, rich services.</strong> Keep kernel policy minimal (mechanism), put
policy in userspace services.</li>
<li><strong>Session-aware, not adversarial-multiuser.</strong> Every object has an owner and
every session has a UID/GID — this keeps the capability model coherent and
costs little — but LazyOS assumes one trusted operator, not concurrent
mutually-distrusting users.</li>
</ol>
<p><em>(Dropped as explicit principles vs. the original plan: "secure by default"
sandboxing rigor and "server-grade reliability" — see §8.)</em></p>
<hr>
<h2>2. Where we are today (honest baseline)</h2>

Area | Today | Gap to target
-- | -- | --
CPU/arch | x86_64, single CPU, no SMP | (target is single-CPU — see §8 for SMP)
Tasks | RR scheduler, 16 slots, kernel stacks, clone/fork/execve/wait4 | priorities, real wait queues, basic signals, process groups
Memory | bump frame allocator (no free), eager mapping, COW fork without refcounts | frame reclaim, refcounts, VMA list, demand paging, page cache
IPC | none beyond futex and clone | Messenger core (handles, parcels, sync + pub/sub)
FS | read-only FAT12/16, root-only, whole-file-at-open | writable FS (ext2, no journal), VFS, permissions, dirs/symlinks, page cache
Users | none (all tasks are root) | single trusted account + session, ownership model, basic login
GUI | kernel mux, 2 fixed windows, tiny-skia-like raster in kernel | userspace compositor, surfaces/shared buffers, XUI toolkit, multi-window
Shell | native sh + BusyBox on the Linux shim | graphical shell, 3 core apps, clipboard, drag&drop
Unix/ABI | Linux syscall shim (busybox sh works) | sockets/pipes/signals completion, keep as compatibility layer
Net | none | loopback, virtio-net, IPv4/UDP/TCP, DNS (LAN only — no TLS/federation)
Observability | serial logs, ABI matrix/coverage | introspection, metrics, tracing, health, event log
Security | none | capability handles + default profiles, friendly denials (no red-team suite)


<hr>
<h2>10. Success metrics (personal-use bar)</h2>
<p><strong>Usable:</strong> a headless image boots, starts services, logs in on the console,
runs a long-lived daemon, serves a TCP echo on the LAN, and survives a service
crash with automatic restart — introspectable via <code>lazyosctl</code>/<code>messengerctl</code>.</p>
<p><strong>Desktop-usable:</strong> you log in graphically, run Files/Editor/Terminal side by
side, copy between them, and drag a file from the shell into the editor — on
software rendering, at interactive latency, in a VM you actually enjoy
booting.</p>
<p><strong>Fabric health:</strong> every Messenger call is attributable (who called what,
when, allowed/denied), and the interface surface is enumerable.</p>
<hr>
<h2>11. Immediate next steps (first PRs) — unchanged</h2>
<ol>
<li><strong>Plan adopted:</strong> milestone <strong>LazyOS Platform</strong>, epic <strong>#52</strong>, stage <strong>S0
#53</strong> (tasks #54–#62), stage <strong>S1 #63</strong> (tasks #64–#70).</li>
<li><strong>S1 spike (thin vertical slice):</strong> <code>msg_call</code> echo between two user tasks —
handles (#64), parcels (#65), transactions (#66), syscalls + bootstrap +
<code>libmessenger</code> echo (#69). Proves the kernel surface on the existing ABI.</li>
<li><strong>S0 groundwork in parallel:</strong> refcounted frames + free (<strong>#54</strong>) unblocks
COW correctness. Soak/unit-test harness is <strong>#62</strong>.</li>
<li><strong>Keep the Linux ABI bench green</strong> as the regression gate for every stage.</li>
</ol>
<hr>
<p><em>See also:</em> <a href="https://github.com/va1erian/lazyos/wiki/Messenger">Messenger specification</a> · <a href="https://github.com/va1erian/lazyos/wiki/Security-Model">Security model</a> · <a href="https://github.com/va1erian/lazyos/wiki/Linux-ABI-Plan">Linux ABI plan</a> · <a href="https://github.com/va1erian/lazyos/wiki/Xui-on-LazyOS">Xui plan</a></p></body></html><!--EndFragment-->
</body>
</html># LazyOS Platform Plan — a Messenger-native personal OS

**One line:** LazyOS is a small x86_64 kernel whose system fabric is **Messenger** —
a kernel-mediated, capability-based RPC and pub/sub layer — on top of which
per-session services, a GPU-less windowed GUI (XUI on tiny-skia), a classic
desktop shell, and local/LAN networking are built, with **friendliness,
transparency, and capability-based security** as first-class properties.

This document is the master plan. The fabric is specified separately in
[`[messenger.md](https://github.com/va1erian/lazyos/wiki/Messenger)`](https://github.com/va1erian/lazyos/wiki/Messenger); the trust
and permission rules in
[`[security-model.md](https://github.com/va1erian/lazyos/wiki/Security-Model)`](https://github.com/va1erian/lazyos/wiki/Security-Model).
Existing focused plans remain valid:
[`[linux-abi-plan.md](https://github.com/va1erian/lazyos/wiki/Linux-ABI-Plan)`](https://github.com/va1erian/lazyos/wiki/Linux-ABI-Plan),
[`[rust-std.md](https://github.com/va1erian/lazyos/wiki/Rust-std-on-LazyOS)`](https://github.com/va1erian/lazyos/wiki/Rust-std-on-LazyOS),
[`[xui-plan.md](https://github.com/va1erian/lazyos/wiki/Xui-on-LazyOS)`](https://github.com/va1erian/lazyos/wiki/Xui-on-LazyOS),
[`[dyon-feasibility.md](https://github.com/va1erian/lazyos/wiki/Dyon-on-LazyOS)`](https://github.com/va1erian/lazyos/wiki/Dyon-on-LazyOS).

> **Scope note (this revision):** LazyOS targets **personal use and play in a
> VM, not production, not adversarial security, not concurrent real users.**
> The architecture keeps its interesting properties — capabilities, a single
> unified IPC fabric, honest observability — but drops the rigor that only
> matters at server/production scale (hardening, quotas, red-teaming, crash
> forensics, SMP). Cut ideas are not abandoned; they're parked in
> [[§8 Phase 2 ideas](https://claude.ai/chat/0edb44d6-d098-41e9-972f-c6a294a17988#8-phase-2--parked-ideas)](#8-phase-2--parked-ideas) so the door stays open without
> bloating the plan that actually needs to ship. History of the original,
> production-scoped plan is preserved in this page's revision history.

---

## 1. Principles

1. **Capability-first.** No ambient authority. Code can only reach a resource if
it holds a handle for it (a file, a service object, a topic, a device).
2. **Async-native, sync as sugar.** One execution model underneath (queues,
transactions, topics); a blocking `call()` is a convenience wrapper.
3. **Observable by construction.** Every service exposes introspection, metrics,
and health *through Messenger itself*; there is no "private" side channel.
This is cheap to keep and it's your debugger — don't cut it.
4. **Friendly failures.** Errors carry a code, a human explanation, a hint, and a
docs link. The OS explains *why* something was denied and *how* to proceed.
5. **Small kernel, rich services.** Keep kernel policy minimal (mechanism), put
policy in userspace services.
6. **Session-aware, not adversarial-multiuser.** Every object has an owner and
every session has a UID/GID — this keeps the capability model coherent and
costs little — but LazyOS assumes one trusted operator, not concurrent
mutually-distrusting users.

*(Dropped as explicit principles vs. the original plan: "secure by default"
sandboxing rigor and "server-grade reliability" — see §8.)*

---

## 2. Where we are today (honest baseline)

| Area          | Today                                                                     | Gap to target                                                            |
| ------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| CPU/arch      | x86\_64, single CPU, no SMP                                               | (target is single-CPU — see §8 for SMP)                                  |
| Tasks         | RR scheduler, 16 slots, kernel stacks, `clone`/`fork`/`execve`/`wait4`    | priorities, real wait queues, basic signals, process groups               |
| Memory        | bump frame allocator (no free), eager mapping, COW fork without refcounts | frame reclaim, refcounts, VMA list, demand paging, page cache            |
| IPC           | none beyond `futex` and `clone`                                           | Messenger core (handles, parcels, sync + pub/sub)                        |
| FS            | read-only FAT12/16, root-only, whole-file-at-open                         | writable FS (ext2, no journal), VFS, permissions, dirs/symlinks, page cache |
| Users         | none (all tasks are root)                                                 | single trusted account + session, ownership model, basic login            |
| GUI           | kernel mux, 2 fixed windows, tiny-skia-like raster in kernel              | userspace compositor, surfaces/shared buffers, XUI toolkit, multi-window |
| Shell         | native `sh` + BusyBox on the Linux shim                                   | graphical shell, 3 core apps, clipboard, drag&drop                       |
| Unix/ABI      | Linux syscall shim (busybox `sh` works)                                   | sockets/pipes/signals completion, keep as compatibility layer            |
| Net           | none                                                                      | loopback, virtio-net, IPv4/UDP/TCP, DNS (LAN only — no TLS/federation)   |
| Observability | serial logs, ABI matrix/coverage                                          | introspection, metrics, tracing, health, event log                       |
| Security      | none                                                                      | capability handles + default profiles, friendly denials (no red-team suite) |

The Linux ABI work (matrix 6/6 + BusyBox `sh`) is the **compatibility bridge**:
prebuilt binaries run, while Messenger becomes the *native* architecture.

---

## 3. Target architecture

```
+----------------------------------------------------------------------+
|  Shell & apps:  LazyShell, Files, Editor, Terminal                    |
+----------------------------------------------------------------------+
|  Toolkits:  XUI (retained widgets)  |  tiny-skia (software canvas)   |
|             libmessenger (sync + async), lazyos-std helper crates    |
+----------------------------------------------------------------------+
|  System services (userspace, over Messenger):                        |
|   init/supervisor   messengerd (registry+pubsub+policy)   accounts   |
|   logind (sessions)   logd/healthd   netd (socket API, DNS, TCP)     |
|   xuid (compositor/session)   fsd/VFS                                 |
+----------------------------------------------------------------------+
|  Kernel (small, mechanism only):                                     |
|   mm (VMA, refcounts, demand paging)   sched (priorities, single-CPU)|
|   Messenger core (handles, channels, parcels, topics, creds, ACL     |
|     hooks, deadlines, shared buffers)                                |
|   VFS core (mounts, inode cache, perm checks)   net core (loopback)  |
|   drivers: ATA/AHCI, virtio (blk/net), PS/2, serial, PIT/TSC          |
|   audit ring, syscall gate + per-process default profile, credentials|
+----------------------------------------------------------------------+
|  Hardware                                                            |
+----------------------------------------------------------------------+
```

Two ABI surfaces coexist:

- **Native ABI (preferred):** Messenger + a small syscall set (memory, threads,
device grants, timers). The GUI, shell, and all new apps use this.
- **Compatibility ABI:** the Linux `syscall` shim, kept for running existing
static binaries (`busybox`, Rust `std` programs). It is a *guest* environment;
its syscalls are still gated by a default capability profile.

---

## 4. Pillars

### 4.1 Messenger (the fabric)

Full spec in [`[messenger.md](https://github.com/va1erian/lazyos/wiki/Messenger)`](https://github.com/va1erian/lazyos/wiki/Messenger). Summary:

- **Objects & interfaces.** A service publishes typed objects; an interface is a
versioned set of methods identified by a hash of its reverse-DNS name.
- **Handles.** Unforgeable, transferable references with rights (`CALL`,
`DUPLICATE`, `TRANSFER`, `MONITOR`). Holding a handle *is* the capability —
this is where security lives, not in a bolt-on policy layer, so it isn't cut.
- **Sync path.** `call(handle, method, parcel) -> reply` as a transaction with a
deadline; nested calls and reentrancy defined; cancellation supported.
- **Async path.** One-way calls plus **topics**: hierarchical names, wildcards,
QoS (latest / buffered N / drop-oldest / reliable-with-ack), retained values,
filters.
- **Kernel stamps identity** (pid/tid/uid/gid/session) on every message and
enforces ACLs; `messengerd` owns naming, fanout, and introspection.
- **Observability built in:** `ListServices`, `GetInterface`, `ListSubscribers`,
`Stats`, transaction tracing, health heartbeats.
- *Trimmed vs. original:* fuzzing/validation rigor on the parcel parser is a
best-effort CI job, not a hard release gate; see §8.

### 4.2 Kernel foundations

- **Memory:** refcounted frames, free lists, per-process VMA list, demand-zero
and file-backed paging, page cache, COW with refcounts.
- **Scheduler:** priorities + fair share, single run queue (no SMP — §8),
wake-on-message, timer wheel.
- **Processes:** process tree, process groups, basic POSIX-ish signals (needed
for Linux ABI and Ctrl-C), general wait queues.
- **Driver model:** device enumeration (ACPI/PCI), IPC to userspace drivers,
DMA-safe shared buffers, interrupt → event delivery through Messenger.

*Trimmed vs. original: OOM policy and per-resource quotas dropped — a single
trusted session doesn't need to be protected from itself. SMP moved to §8.*

### 4.3 Sessions & services

- **Accounts:** a single trusted account is enough; ownership (UID/GID) is
still modeled so the capability system stays coherent, but there's no
multi-account login flow, password hashing service, or elevation daemon to
build yet.
- **Sessions:** `logind` creates one console session; owns the session bus
namespace and default service ACLs; the compositor and desktop shell run
inside it.
- **Supervision:** `init` starts system services, restarts crashes with
backoff, tracks dependencies; socket/service activation via `messengerd`.

*Trimmed vs. original: Argon2/`keyd` credential verification, per-user quotas,
and a dedicated elevation service are dropped — see §8.*

### 4.4 Storage

- **VFS core:** mounts, inodes, dentry cache, permissions, symlinks, `statfs`.
- **First writable FS:** ext2 read/write, no journal. If a test image gets
corrupted, `mkfs` and move on — there's no data anyone depends on.
- **Persistent device:** virtio-blk driver; the boot FAT stays as the
recovery/EFI volume.

*Trimmed vs. original: journaling/ordered-mode and a future log-structured
native FS with snapshots are dropped — see §8.*

### 4.5 GUI stack

- **Userspace compositor (`xuid`)** owns the framebuffer (granted as a device
capability), composites surfaces, decorates windows, routes input, implements
the display protocol over Messenger.
- **Surfaces & zero-copy:** apps render into shared buffers negotiated through
Messenger; damage regions keep software rendering fast enough at 1080p for a
single session.
- **XUI userspace toolkit:** `tiny-skia` painter core + widget tree + theming;
a LazyOS backend presents via the compositor protocol.
- **Inter-app interaction, still as Messenger services:**
  * **Clipboard:** selection ownership, MIME-typed data offers, lazy transfer.
  * **Drag & drop:** compositor-mediated protocol, source offers/target accepts.
  * **Shell integration:** MIME database + "open with" registry.
- One compositor, one session — remote/multi-session display is parked (§8).

### 4.6 Desktop shell & apps (classic experience, trimmed)

- **LazyShell:** desktop, icons, taskbar, start menu, run dialog, window
controls, Alt-Tab, context menus, **Win95 theme** as the flagship look.
- **Core apps (v1 — ship with exactly these three):** File Manager, Text
Editor, Terminal (native shell + BusyBox).
- **Shell scripts:** `sh` continues to work; `lazyosctl` exposes the same
introspection as the GUI.

*Trimmed vs. original: Paint, Calculator, Settings/Control Panel, Task
Manager, Help viewer, and a package installer are all real but non-load-
bearing — parked as stretch goals once the platform is fun to use (§8).*

### 4.7 Networking (local + LAN only)

- **Stage 1 — local:** loopback + in-kernel socket core; local IPC never
needs sockets because Messenger *is* the local transport.
- **Stage 2 — LAN:** virtio-net, Ethernet/ARP/IPv4/ICMP/UDP/TCP, DHCP client,
DNS resolver (`netd`). Good enough to `ping` and run a TCP echo service on
your home network.

*Trimmed vs. original: TLS-terminated HTTP/SSH-like daemons and Messenger-
federation-over-network are a second IPC-hardening project wearing a network
hat — parked (§8), not needed for personal/play use.*

### 4.8 Security (summary — keep the shape, drop the adversarial rigor)

Identity in credentials, UNIX-style permissions on VFS, capability rights on
handles, a **hardcoded default profile per process type** (not a full policy
language/compiler), per-call checks at the kernel Messenger boundary, an
event log, and friendly denials that explain themselves. This is nearly free
once the capability model exists — it isn't a bolt-on, it's Messenger working
as designed.

*Trimmed vs. original: full sandbox policy language, signed bundles/install
consent, and a red-team CI suite are production/adversarial concerns —
parked (§8). You're not defending against malware; you're running your own
code.*

### 4.9 Transparency & developer experience

- `lazyosctl`: system state, services, mounts, sessions, health.
- `messengerctl`: list services/topics/methods, live stats, trace a call, tail
a topic, inspect policy decisions.
- **Event log** (`logd`): structured records (boot, services, denials,
logins), queryable.
- `explain <error>`: diagnostics with fixes.

*Kept in full — this is high value-per-effort and it's what keeps a solo
project debuggable instead of frustrating. Docs-generated-from-IDL and a
`doctor` command are nice-to-haves, not blockers.*

---

## 5. Stages (roadmap)

Each stage is independently valuable and ends with a demo recorded in CI.
Sizes are rough (S/M/L/XL).

### S0 — Kernel foundations (L)

**Goal:** a base to build on.
**Deliverables:** refcounted frames + free; VMA list; demand-zero paging; COW
refcounts; generalized wait queues; process tree; basic signals; priorities;
kernel unit-test harness.
**Acceptance:** a soak test allocates/frees millions of frames with bounded
memory; `fork`/COW across many generations does not leak; `kill` terminates a
process tree.
**Depends on:** nothing.

### S1 — Messenger core (XL)

**Goal:** the sync + async kernel fabric, with capability enforcement built in
from the start (this *is* the security model, not a later addition).
**Deliverables:** handle table + rights; channels; parcels; transactions with
deadlines; one-way; shared buffers; kernel credential stamping; ACL hook
points; `messenger` syscall family; bootstrap channel from `init`.
**Acceptance:** echo service ping-pong at reasonable latency; handle rights
enforced; forged-credential attempt fails; parcel parser has basic fuzz
coverage (best-effort, not a blocking gate).
**Depends on:** S0.

### S2 — System services, registry, pub/sub (L)

**Goal:** usable fabric.
**Deliverables:** `messengerd` (namespace, activation, fanout, retained
topics); `init` supervisor; `logd`; IDL compiler (`midlc`) with Rust codegen;
`libmessenger` (blocking + async); `messengerctl`.
**Acceptance:** services start on demand; pub/sub fanout with QoS;
`messengerctl trace` shows a live transaction.
**Depends on:** S1.

### S3 — Session & writable storage (M, shrunk from XL)

**Goal:** a usable single-user "real" baseline.
**Deliverables:** ext2 read/write + VFS + permissions; virtio-blk; a single
trusted account + home directory; `logind`; ownership checks (deny
cross-owner access as a sanity test, not a security boundary).
**Acceptance:** log in on the console, own files with modes, `df`/`du` work.
**Depends on:** S0–S2.

*(Dropped from original S3: Argon2/`keyd`, per-user service namespaces,
elevation service, quotas — see §8.)*

### S4 — GUI stack (L)

**Goal:** windows and inter-app interaction.
**Deliverables:** device-granted framebuffer; `xuid` compositor + display
protocol; shared-buffer surfaces; XUI toolkit on tiny-skia; input routing;
clipboard service; drag&drop; MIME/open-with registry.
**Acceptance:** two XUI apps in real windows; copy/paste between them; drag a
file from the shell onto the editor; smooth composite at 1080p for simple
scenes (software).
**Depends on:** S2 (IPC), S0 (shared memory).

### S5 — Desktop shell & 3 apps (M, shrunk from L)

**Goal:** the classic experience, minimal app set.
**Deliverables:** LazyShell (desktop/taskbar/start/menus/Win95 theme), Files,
Editor, Terminal.
**Acceptance:** a user logs in and, using only the GUI, edits a file, copies
it between apps, and browses the filesystem.
**Depends on:** S3–S4.

### S6 — Networking: local + LAN (L, shrunk from XL)

**Goal:** local-first connectivity, then LAN. Stop here.
**Deliverables:** socket core + loopback; virtio-net; IPv4/UDP/TCP; DHCP; DNS
service.
**Acceptance:** `ping` loopback/LAN; a TCP echo service reachable from another
machine.
**Depends on:** S2–S3.

### S7 — Release & polish (S, shrunk from M, merged security-in-S1)

**Goal:** something you'd actually boot for fun.
**Deliverables:** structured boot log; a release image (raw/ISO); a basic CI
matrix (boot, desktop smoke, ABI bench); `lazyosctl`/`messengerctl` polish.
**Acceptance:** one-command boot of a release image; CI publishes artifacts
and the compatibility matrix.
**Depends on:** S0–S6.

*(Dropped: crash-dump/symbol service, docs portal generated from IDL — nice
later, not blocking. SMP, security hardening/red-team, TLS/federation, and
the extra apps are Phase 2 — see §8, not numbered stages here.)*

---

## 6. Testing & CI strategy

| Layer     | Method                                                                 |
| --------- | ------------------------------------------------------------------------ |
| Kernel    | unit tests (frame math, VMA, parcel codec), soak tests                   |
| Messenger | protocol conformance suite; basic parcel fuzzing; deadline/cancel tests  |
| Syscalls  | the existing Linux ABI bench (keep green); native ABI tests              |
| GUI       | headless screenshot tests + scripted input sessions; golden images       |
| Security  | capability enforcement unit tests (no dedicated red-team suite for v1)   |
| Perf      | micro-benchmarks (IPC latency/throughput, fork, composite fps), informal |

All of it runs headless in QEMU today; the same `qemu_shot`/`qemu_session`
tooling is reused for desktop sessions.

---

## 7. Compatibility strategy

- **Native first:** new apps target Messenger + the native ABI.
- **Linux ABI preserved:** the shim stays; it is the porting path for existing
binaries and current `std` support.
- **No dynamic linking** (static binaries).
- **Stable-ish Messenger contract:** interfaces are versioned; the IDL hash and
generated docs are the reference — kept informal rather than a hard append-
only guarantee, since this isn't shipping to third parties yet.

---

## 8. Phase 2 / parked ideas

Everything here is a real, interesting idea that got cut *for now* because it
only pays off at a scale (production, multiuser, adversarial, distributed)
this project isn't targeting. Nothing below is abandoned — it's just not
blocking a fun, usable v1. Revisit any of these only if a specific personal
itch shows up (e.g. wanting to test permission boundaries as a learning
exercise, or actually running two machines).

- **SMP & performance** (per-CPU scheduling, fine-grained locks, profiling,
zero-copy everywhere). Single-CPU is fine for one user; this is a v2
curiosity project, not a platform requirement.
- **Full adversarial security hardening:** policy language + compiler, app
manifests + install consent, signed bundles, red-team CI suite, audit
viewer. Worth doing only if untrusted code or other people ever run on this
box.
- **Multiuser-for-real:** Argon2/`keyd` password verification, per-user
service namespaces, disk/CPU/mem/fd quotas, an elevation service. Revisit if
you want distinct logins/personas rather than one trusted session.
- **Filesystem journaling / log-structured FS with snapshots.** Only matters
if you'd be upset about losing a test image.
- **Networking stage 3–4:** TLS-terminated HTTP/SSH-like daemons via `keyd`,
and Messenger-over-network federation across hosts. A second hardening
project wearing a network hat — fun someday, not needed to `ping` a friend's
VM on the LAN.
- **Extra apps:** Paint, Calculator, Settings/Control Panel, Task Manager
(with live Messenger traffic graphs), Help viewer, a package/install
manager for signed bundles. Add these once the 3-app v1 is actually
pleasant to use daily.
- **Crash dumps + symbol service, docs portal generated from IDL.** Useful
polish, not a blocker for a personal project you already understand.
- **Remote/multi-session display.** One compositor, one session is enough
until there's a reason for more.

---

## 9. Top risks (updated)

| Risk                                   | Impact         | Mitigation                                                             |
| --------------------------------------- | -------------- | ----------------------------------------------------------------------- |
| S1 (Messenger) is still XL and everything downstream depends on it | delays whole project | Land the thin vertical slice (echo call) from §10 before building out full transaction/deadline semantics |
| Scope creep back in via "just one more feature" | never ships | New ideas default to §8 (Phase 2) unless they're required for one of the 3 v1 apps to work |
| Kernel IPC is still the attack surface, even without red-teaming | crashes, not security incidents at this scope | Keep basic fuzzing and unit tests; accept "crashes ugly" over "silently corrupts" as the bar, not full adversarial hardening |
| Software compositing too slow | UX | damage regions, shared buffers, tight/simple themes, measure early |
| Dual ABI drift | confusion | IDL is the single source of truth; Linux shim is explicitly a guest |

---

## 10. Success metrics (personal-use bar)

**Usable:** a headless image boots, starts services, logs in on the console,
runs a long-lived daemon, serves a TCP echo on the LAN, and survives a service
crash with automatic restart — introspectable via `lazyosctl`/`messengerctl`.

**Desktop-usable:** you log in graphically, run Files/Editor/Terminal side by
side, copy between them, and drag a file from the shell into the editor — on
software rendering, at interactive latency, in a VM you actually enjoy
booting.

**Fabric health:** every Messenger call is attributable (who called what,
when, allowed/denied), and the interface surface is enumerable.

---

## 11. Immediate next steps (first PRs) — unchanged

1. **Plan adopted:** milestone **LazyOS Platform**, epic **#52**, stage **S0
#53** (tasks #54–#62), stage **S1 #63** (tasks #64–#70).
2. **S1 spike (thin vertical slice):** `msg_call` echo between two user tasks —
handles (#64), parcels (#65), transactions (#66), syscalls + bootstrap +
`libmessenger` echo (#69). Proves the kernel surface on the existing ABI.
3. **S0 groundwork in parallel:** refcounted frames + free (**#54**) unblocks
COW correctness. Soak/unit-test harness is **#62**.
4. **Keep the Linux ABI bench green** as the regression gate for every stage.

---

*See also:* [[Messenger specification](https://github.com/va1erian/lazyos/wiki/Messenger)](https://github.com/va1erian/lazyos/wiki/Messenger) · [[Security model](https://github.com/va1erian/lazyos/wiki/Security-Model)](https://github.com/va1erian/lazyos/wiki/Security-Model) · [[Linux ABI plan](https://github.com/va1erian/lazyos/wiki/Linux-ABI-Plan)](https://github.com/va1erian/lazyos/wiki/Linux-ABI-Plan) · [[Xui plan](https://github.com/va1erian/lazyos/wiki/Xui-on-LazyOS)](https://github.com/va1erian/lazyos/wiki/Xui-on-LazyOS)