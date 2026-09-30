# LazyOS

A small, single-address-space-per-task, preemptive x86_64 OS written in Rust:
bitmap-font console, `alloc`, a FAT12/16 filesystem, PS/2 keyboard + mouse,
tiny-skia graphics, **ring-3 programs with `int 0x80` syscalls**, preemptive
scheduling and a terminal multiplexer.

- Repository: https://github.com/va1erian/lazyos
- Run it: `python tools/run_demo.py` (two windows; `Tab` switches focus)
- CI: headless QEMU screenshots are published to the `screenshots` branch

## Plans & design notes

- **[[Linux ABI Plan]]** — run prebuilt `x86_64-unknown-linux-musl` static
  binaries (including Rust `std`) by implementing the Linux x86_64 ABI.
- **[[Linux ABI Compatibility]]** — the conformance test bench and the
  live compatibility matrix used to track progress
  ([[Linux ABI Matrix]], [[Linux ABI Coverage]]).
- **[[Rust std on LazyOS]]** — what it takes to run Rust's `std` (context for
  the Linux-ABI route vs. a native `std` port).
- **[[Xui on LazyOS]]** — running an `xui` app in the tiny-skia software canvas
  renderer inside a LazyOS window.
- **[[Rhai in LazyOS]]** — feasibility of a Rhai-based interpreter.
- **[[Platform Plan]]** — the master roadmap: a Messenger-native, multiuser
  LazyOS with a GUI, desktop shell, networking, and friendly/transparent/secure
  design.
- **[[Messenger]]** — the system fabric: kernel-mediated RPC and pub/sub
  specification (handles, parcels, topics, IDL, introspection).
- **[[Security Model]]** — identity, permissions, sandboxing, secrets, and audit.
- **[[Driver Architecture Plan]]** — a generic two-tier driver model (kernel device core + unprivileged userspace drivers) integrated with Messenger and the security model; first drivers are QEMU's virtio-net and virtio-sound.
- **[[Shutdown Plan]]** — structured, hygienic shutdown: `init` orchestrates a reverse-dependency, deadline-bounded userspace teardown before the kernel `power()` call.

## Make targets

```bash
python tools/run_demo.py                      # boot the demo
python tools/screenshot/qemu_shot.py --out shots --at 10,14,18 --image target/lazyos.img
python tools/screenshot/pngstats.py shots/*.png --min-nonblack 0.01
```

## Status at a glance

| Area | State |
|---|---|
| Boot / framebuffer console | ✅ |
| `alloc`, heap | ✅ |
| Interrupts, timer, PS/2 keyboard + mouse | ✅ |
| FAT12/16 filesystem | ✅ (read-only) |
| Ring-3 ELF programs + syscalls | ✅ (`int 0x80`) |
| Preemptive multitasking + multiplexer | ✅ |
| Linux ABI compatibility | ✅ shim: `hello`/`alloc`/`hashmap`/`file`/`time`/`thread` fixtures pass — see [[Linux ABI Plan]] |
| Rust `std` (static musl) | ✅ runs via the Linux ABI shim |
| Threads, `fork`/`execve`/`wait4` | ✅ |
| BusyBox `sh` shell | ✅ interactive (`echo`, `pwd`, `ls`, `cat`) |
| `xui` canvas apps | 🚧 see [[Xui on LazyOS]] |
| Messenger fabric, GUI, multiuser | 🚧 see [[Platform Plan]] |
