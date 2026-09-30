# Shutdown plan

A structured, hygienic shutdown for LazyOS: `init` orchestrates an orderly
userspace teardown, then hands the machine to the kernel's `power()` syscall.
This plan builds on the existing kernel power path and the `messenger_async`
graceful-stop clause. See also [`platform-plan.md`]([[Platform Plan]]),
[`architecture/processes.md`](https://github.com/va1erian/lazyos/blob/main/docs/architecture/processes.md) and
[`messenger.md`]([[Messenger]]).

## 1. Where we are today

- **Kernel power path.** Syscall 21 (`power(op)`) in
  `kernel/src/process/power.rs` requires `CAP_SYS_ADMIN`. It runs
  `fs::sync_all()` (which marks ext2 clean), disables interrupts, then resets
  via the 8042 (reboot) or writes the QEMU ACPI ports (shutdown), falling back
  to `halt()`.
- **What is missing above it.** `init` (`user/src/bin/init/*`) supervises
  services with restart policies and dependencies but has no stop phase.
  Nothing tells userspace to quiesce before `power()` runs.
- **Consequences.**
  - `confd` may be mid-way through its `store.tmp` -> fsync -> rename write,
    and `logd` may hold unflushed buffers.
  - `xuid` and apps get no chance to save state.
  - The supervisor would restart any exiting service (`Restart::Always`).
  - There is no deadline, so one hung service can block the sequence.
- **Building blocks that already exist.**
  - The `shutdown { method }` clause of the `messenger_async` service macro:
    a graceful-stop control message no one drives yet.
  - `init`'s `Phase` model (`pending`/`running`/`restarting`/`stopped`/`failed`)
    and per-service `deps`.
  - `logind` sessions and the `topics.midl` pub/sub fabric.

## 2. Design principles

1. **`init` is the single orchestrator.** The kernel only stops the machine; it
   never decides what userspace does first.
2. **Reverse dependency order.** Dependents stop before their dependencies:
   apps, then shell and `xuid`, then services, with `confd`/`logd`/`messengerd`
   last.
3. **Every phase has a deadline.** A hung service is killed, logged and
   skipped. It never blocks power-off.
4. **Idempotent and one-way.** After the first request `init` enters
   `Stopping`; further requests are no-ops. Restart policies are suspended and
   `Launch` returns `EBUSY`.
5. **Authority.** Any logged-in user may request shutdown or reboot for now (a
   restrictive policy may follow; see section 8). The kernel's `CAP_SYS_ADMIN`
   gate stays as defence in depth: `init`, which holds the capability, is the
   only caller of `power()`, and it decides on the requester's behalf.
6. **Observable.** Each phase is announced on a topic and written to the
   serial log so tests and the GUI can follow it.

## 3. The sequence

| Phase | Owner | Action | Deadline |
|---|---|---|---|
| 0. Request | caller -> `init` | `init.Shutdown(mode, reason)` returns an ack immediately. `init` publishes `system/power/stopping`. | - |
| 1. Freeze | `init` | Set `Stopping`. Suspend restarts and autostart; refuse `Launch`. `logind` stops accepting logins. | - |
| 2. Sessions and apps | `init` -> `xuid` | SIGTERM session children in reverse launch order. `xuid` shows a "Shutting down..." screen. Apps may save state on `system/power/stopping`. | ~5 s, then SIGKILL |
| 3. Services | `init` | For each service with no live dependents, send its Messenger `shutdown` control message and wait for reply or exit. Independent leaves stop in parallel. | ~3 s each, then kill |
| 4. Persist | `confd`, `logd` | `confd` finishes any in-flight atomic write and fsyncs. `logd` flushes its ring. Both stop last among services. | ~3 s |
| 5. Reap | `init` | Reap all children; no zombies or open handles remain. Log `init: userspace quiesced (killed=N)`. | - |
| 6. Kernel | `init` -> `power()` | Syscall 21: `sync_all`, ext2 clean bit, ACPI or 8042, `halt()` as fallback. | - |

### Kernel hardening for phase 6

- Refuse or warn when other tasks still hold write handles at `sync_all`.
- Add a non-QEMU ACPI PM1a poweroff path (parse the FADT).
- Watchdog: if `init` dies or stalls past a global timeout (~20 s), the kernel
  (or `healthd`) forces the sequence: kill all user tasks, `sync_all`, power
  off.

## 4. Interfaces (MIDL first)

Per `AGENTS.md`, every Messenger interface is defined in `idl/` and generated
with `midlc`.

- **`idl/init.midl`**: add
  `method Shutdown(mode: PowerMode, reason: String) -> (accepted: Bool, phase: String)`
  and `enum PowerMode { PowerOff, Reboot }`. Expose the stopping phase in the
  `Services()` response.
- **`idl/topics.midl`**: add `system/power/stopping` and `system/power/phase`
  carrying phase name, mode and a monotonic deadline.
- **Service contract**: wire the `shutdown { method }` clause into every
  daemon. A shared `Lifecycle` MIDL snippet gives all services one
  `Shutdown() -> ()` method instead of per-service constants.
- **Clients**: the shell's `shutdown`/`reboot`, the xuid start-menu power
  entries and `messengerctl` all call `init.Shutdown`. None call `power()`
  directly any more.

## 5. Failure handling

| Case | Behaviour |
|---|---|
| Service ignores the stop message | Kill after its deadline; log `init: <svc> killed`. |
| Dependency cycle or missing dep | Fall back to reverse start order; log a warning. |
| `init` crashes mid-shutdown | Kernel watchdog kills user tasks, `sync_all`, powers off. |
| `sync_all` fails | Log and continue; ext2 stays dirty so the next boot fscks. |
| Second request while stopping | Return `accepted: true` with the current phase. A `force` flag skips to phase 5. |
| Reboot vs power-off | Identical until phase 6, which selects the kernel op. |

## 6. Test plan

Required by `AGENTS.md`: correctness and stress/soak coverage, and
`python tools/test/run.py --accel none` must pass.

**Kernel correctness** (`kernel/src/tests/`, new `power_suite`; the actual stop
stays stubbed under `lazyos_tests`):

- Gate: no `CAP_SYS_ADMIN` -> `EPERM`; bad op -> `EINVAL` (existing).
- `sync_all` on a dirty ext2 leaves it clean and remounts without the dirty flag.
- Open writers at sync are refused or warned about.
- A double `power` call is safe.

**Stress and soak:**

- Repeated `sync_all` under concurrent ext2 writers for many generations: no
  lost data, no leaks.
- Fork/exit storm while the kill-all-user-tasks path runs: no zombies.

**Userspace** (`init/selftest.rs` style):

- Reverse-topological ordering on a synthetic service graph.
- Deadline test with `flaky.rs`-style services that hang on stop.
- A crash during `Stopping` is not respawned.
- `Launch` returns `EBUSY` during shutdown.

**End to end** (`qemu_session.py` script):

- Type `shutdown` in the shell; assert the serial log shows the phases in
  order, then `power: filesystems synced`, then QEMU exits. Screenshot the
  shutting-down screen and check it with `pngstats.py`.
- Write a file on `/data`, shut down, reboot: the file survives and ext2
  mounts clean.
- Kill `init`: the watchdog still powers off.

Also run the Linux ABI bench as a regression check.

## 7. Delivery stages

1. **S-a: lifecycle plumbing.** `Stopping` state in `init`, the `Shutdown`
   MIDL method, reverse-order stop of existing services, deadlines, shell
   wired to it. Works headless.
2. **S-b: service cooperation.** Shared `Lifecycle` interface; `confd`
   finishes its atomic write and `logd` flushes on stop; `system/power/*`
   topics.
3. **S-c: GUI.** xuid power menu entries (shut down, restart), the
   shutting-down overlay, and a confirm dialog.
4. **S-d: kernel hardening.** Watchdog fallback, open-writer check,
   FADT-based ACPI.
5. **S-e: docs.** Update `architecture/processes.md` and `userland.md`; add a
   "Shutdown" section to `platform-plan.md`.

## 8. Decisions and deferred items

- **Who may shut down:** any logged-in user, for now. A tighter policy (root
  and the console session only, or a `confd`-configured policy) can come
  later without changing the sequence.
- **App veto or delay** (e.g. an "unsaved changes" prompt): deferred. If
  added, it needs a hard timeout so an app can never block shutdown.
- **Reboot reason record** (a boot-record page so the next boot can log why it
  restarted): deferred.
