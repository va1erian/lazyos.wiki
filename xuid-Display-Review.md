# xuid / display protocol review

A read-through review of the `xuid` compositor and the `os.lazy.display.v1`
Messenger interface (2026-09-29, at `665c789`). **Nothing here was profiled**:
performance claims come from reading the code, so measure before and after
(hover session script in `tools/screenshot/qemu_session.py`, `pngstats` for
pixel equality). Architecture background: [architecture/display.md](architecture/display.md).

## What is good

- **Security model.** Owner-only `Commit`/`DestroySurface`/`DragStart`;
  privileged operations check kernel-stamped credentials; rejected handles are
  closed; drag & drop moves clipboard tokens, never payload bytes.
- **Zero-copy buffer handoff** between client and compositor.
- **Sensible semantics**: surface-relative pointer coordinates, damage
  rectangles, append-only method ids, pointer-move coalescing (#339).

## Performance findings

1. **Per-pixel `pixel()` primitive.** `Canvas::fill`/`blit`/`text`/`cursor`
   (`user/src/messenger/display/canvas.rs`) clip and bounds-check every pixel and
   write four bytes separately; glyphs and the cursor are many 1x1 `fill`s.
   Clip the rectangle once and copy rows (`copy_from_slice`, `u32` row fill);
   draw glyphs from a row mask. Tracked in #341 (part 2).
2. **`repaint` recomposites everything under the damage.** It fills the
   background, then redraws every window's chrome and content in z-order. Skip
   surfaces fully hidden by an opaque window above, clip chrome to the damage,
   and only fill background where nothing covers it.
3. **Cursor motion repaints a small rect from scratch** on every move. Consider
   a saved-under buffer. (Lower priority; the win is a small rect.)
4. **Input wake-up.** The main loop polls input and waits on requests with a
   2-tick deadline, so idle input latency is up to two ticks. May already be
   mitigated by #338-#340; check before acting.
5. **`present` is a memcpy** from the screen buffer to the framebuffer, with no
   frame pacing or vsync. Zero-copy scanout is the documented S8 follow-up.

## API findings

- **`Commit` is a blocking RPC with an empty reply.** Make the hot path
  pipelined: a oneway commit (or `Present(surface, buffer, damage: Array<Rect>)`)
  plus a `FrameDone(surface, seq)` event for pacing.
- **Buffer lifecycle is implicit.** `AttachBuffer` replaces a buffer the
  compositor may still be reading (tear risk). Add a `BufferRelease` event or
  double-buffer semantics.
- **Errors are a hand-written field 15** outside the generated range: the one
  hole in the everything-is-MIDL rule. Generate a `Result` envelope (or a
  `throws Errno` clause) so stubs return `Result<Reply, Errno>` uniformly.
- **Handles and buffers are typed only in prose** ("`handles[0]`" in comments).
  Add `Handle<Interface>` and `Buffer` field types to MIDL so a bad transfer
  fails at codegen.
- **One interface carries requests and events.** Splitting into `display.v1`
  (requests), a typed events interface (client-implemented) and a privileged
  `shell.v1` would let name resolution replace per-call uid/cap checks. Mostly
  cosmetic beyond the typing above; do it with the MIDL changes.
- **Smaller items**: a `ThemeChanged` shell event (theme is pulled once via
  `GetTheme`); pointer enter/leave and modifier state are not delivered to
  clients; the desktop context menu hardcodes app names in the compositor
  (`xuid/menu.rs`) and should query the app registry instead.

## Structure findings

- `handle_event`/`handle_request` thread 9-13 `&mut` parameters and `repaint`
  needs `#[allow(clippy::too_many_arguments)]`. A single `Compositor` struct
  (surfaces, focus, drag, shell subscriber, screen) would let methods keep
  invariants in one place ("focus changed, so emit `FocusChanged` and repaint").
- `xuid.rs` module docs are issue-by-issue history; fold them into
  `architecture/display.md`.

## Retracted from the first draft

- "Move the background fill after the windows" (wrong; skip fill only where
  covered).
- "One slow client can stall the desktop" (`Commit` blocks the client, not the
  compositor; the compositor's cost is `repaint` + `present`).
- The "10-50x" `Canvas` speedup was a guess.
- `PointerBatch` is probably unnecessary given #339.

## Recommended order

1. Row-wise `Canvas` (#341 part 2).
2. `Compositor` struct plus occlusion-aware, damage-clipped `repaint`.
3. Commit v2: pipelined present, `FrameDone`, buffer release.
4. MIDL: typed `Handle<T>`/`Buffer`, generated error envelope, interface split.
