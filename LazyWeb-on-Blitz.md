
Plan for replacing NetSurf in LazyWeb with [Blitz](https://github.com/DioxusLabs/blitz), and how
Blitz was built and run on LazyOS on 2026-10-06. Status: **feasibility proven, port not started.**
The wider study (from-scratch engine estimates, Max 20x throughput, NetSurf patching) is the
project's Claude Doc "How long to build a NetSurf-class HTML engine with Claude Max 20x".

## Why Blitz

- A modular Rust HTML/CSS engine (MIT or Apache-2.0) on Servo's **Stylo** (MPL-2.0, the Firefox
  style system), **Taffy** (MIT: block, flex, grid, floats) and **Parley** (MIT/Apache: text layout),
  with html5ever for parsing. Beta; its authors show it rendering Wikipedia and old Reddit without JS.
- It covers what NetSurf lacks for Wikipedia's Vector 2022 skin (lazyos#632): CSS grid, `var()`,
  `opacity`, SVG, inline `::before`/`::after`.
- Licences: the whole tree is MIT, Apache-2.0 dual, MPL-2.0, BSD, Zlib or Unicode-3.0; no
  Apache-2.0-only crate. Without NetSurf, LazyWeb no longer has to be GPL-2.0-only.
- Size: Blitz's own code is about 31,500 lines of Rust (blitz-dom 23,800, paint 6,000,
  stylo_taffy 1,600) at commit 2335458.

## Feasibility results

A render probe (Blitz's DOM, style, layout and paint crates, the `vello_cpu` CPU rasteriser, no
window, no GPU, LazyOS's Droid/JetBrains Mono fonts) was built for LazyOS and booted as init.

| Check | Result |
| --- | --- |
| Build for `x86_64-unknown-linux-musl` | first try; 210 crates, all pure Rust, no C compiler; 2 min 46 s cold |
| Binary | 19.5 MB stripped (static-pie), including about 2 MB of compiled-in pages and fonts |
| Runs on LazyOS (TCG, no KVM) | yes, with sequential styling and with Stylo's parallel (rayon) styling |
| Correctness | the guest's PNG of the theoldnet fixture is byte-identical to the host's |
| theoldnet fixture, TCG | 1.4 s: parse 0.28 s, style+layout 0.32 s, paint 0.34 s (host: 33 ms) |
| GitHub repo page + 1.2 MB Primer CSS (npm), TCG | 2.3 to 2.9 s total; parse 0.4 to 0.6 s, style+layout 0.5 to 0.75 s, paint of 1280x3000 0.5 to 0.6 s. NetSurf's style+layout on a similar page was 1.3 to 2.3 s (2026-10-04) |
| Kernel | one 3 ms interrupts-off stretch in munmap: `IRQOFF:MAX abi=linux nr=11 ... from=kernel/src/process/linux/mod.rs:222 to=kernel/src/mem/uspace.rs:317` (needs a poll point) |

Not measured yet: memory use on large pages, Wikipedia itself (the cloud sandbox blocks it).

Gaps found:
- **Legacy presentational attributes**: Blitz maps only a few (`bgcolor`, `width`, `height`,
  `align`, `hspace`/`vspace`, table cell basics). It ignores body `text`/`link`/`vlink`,
  `<font color size face>`, table `border`/`cellpadding`, `background`. theoldnet renders dark text
  on navy with no tiled background. NetSurf's equivalent is `content/handlers/css/hints.c`, 1,370
  lines. Fix in `synthesize_presentational_hints_for_legacy_attributes` (`blitz-dom/src/stylo.rs`),
  ideally upstream.
- **Floats** are behind blitz-dom's non-default `floats` feature: enable it.
- **Image formats**: the workspace pins `image` with `default-features = false`; the app must enable
  `png`, `jpeg`, `gif`, `webp`.

## Port plan (about 5,000 to 7,000 lines, 3 to 6 weeks on Claude Max 20x, estimate)

1. **Pin Blitz** as a git dependency of `xui-app/web` (or fork it under va1erian if patches pile up;
   MIT/Apache allows relicensing changes as GPL-3.0-or-later, Stylo's own files stay MPL-2.0).
   Features: `blitz-dom` with `svg`, `woff`, `floats`, without `system-fonts`; register LazyOS fonts
   and generic families through a parley `FontContext` (see the probe).
2. **Network**: implement `blitz_traits::net::NetProvider` over LazyWeb's existing fetcher
   (`xui-app/web/src/fetch/`, ureq + rustls + nettls-crypto). Keep the per-fetch threads, DNS cache,
   `WEB:FETCH`/`WEB:TIME` lines and the download path.
3. **Window**: render with `anyrender_vello_cpu` into an RGBA buffer for the visible viewport and blit
   it into the xui canvas; scrolling via blitz-dom's scroll API; map xui mouse, wheel, keyboard and
   IME events to blitz-dom's event types (blitz-shell's winit glue is the reference).
4. **Navigation**: a `NavigationProvider` for links and form submission, wired to LazyWeb's history,
   `about:` pages, status bar (hover URL), `mailto:`/scheme launches through `mimed`, downloads.
5. **Legacy attributes** (above), with a fixture test.
6. **Harness**: keep `tools/web/run.py` and its markers (`WEB:UP:PASS`, `WEB:LOAD`, `WEB:TITLE`,
   downloads, launches); add a host-side compare loop that renders saved pages (example.com,
   theoldnet, saved Wikipedia `Main_Page` and `1762`) and diffs them against Chromium (Playwright is
   in the sandbox), plus Blitz's WPT runner for regressions.
7. **Remove NetSurf**: drop `xui-netsurf` from LazyWeb, drop the zig build for it, relicense LazyWeb,
   lift the GPL-2.0-only crate rule for it in AGENTS.md.
8. Kernel: add a poll point in the munmap path flagged above.

Risks: memory on heavy pages in a 1 GiB guest; the real-page bug tail (compare loop above);
Blitz is beta with essentially one main author, so expect to carry patches.

## How Blitz was built and run on LazyOS

Everything below ran in a Linux cloud sandbox with no KVM (QEMU TCG).

```bash
# 1. Sources
git clone https://github.com/DioxusLabs/blitz && cd blitz      # tested at 2335458
rustup target add x86_64-unknown-linux-musl

# 2. Add the probe as a workspace member: create apps/lazyprobe/{Cargo.toml,src/main.rs}
#    (below) and add "apps/lazyprobe" to [workspace] members in the root Cargo.toml.

# 3. Host build and run (renders a file to PNG)
cargo build --release -p lazyprobe
./target/release/lazyprobe LAZYOS/tools/web/fixtures/theoldnet.com/index.html out.png 1000 1

# 4. LazyOS build: static musl, stripped
cargo build --release -p lazyprobe --target x86_64-unknown-linux-musl
strip -o lazyprobe.elf target/x86_64-unknown-linux-musl/release/lazyprobe

# 5. Embed it as init in a LazyOS image and boot headless
cd LAZYOS
LAZYOS_INIT=/path/to/lazyprobe.elf LAZYOS_OS_SIZE=256M LAZYOS_RESET_OS=1 cargo build
cat > probe_session.json <<'J'
[{"wait_for": "PROBE:UP", "timeout": 600},
 {"wait_for": "PROBE:ALL:PASS", "timeout": 1800},
 {"quit": true}]
J
python tools/screenshot/qemu_session.py --image target/lazyos.img --out shots/probe \
    --script probe_session.json --accel none     # apt install qemu-system-x86 if missing
grep PROBE: shots/probe/serial.log | grep -v PNG:
```

With no arguments the probe runs in "init mode": it renders pages compiled into the binary and prints
`PROBE:TIME:<page>:<step>:<ms>` and `PROBE:DONE:...` lines, plus the theoldnet render as base64
`PROBE:PNG:` lines. Decode them to compare with the host:

```python
import base64
l = [x.split("PROBE:PNG:", 1)[1].strip() for x in open("shots/probe/serial.log", errors="ignore") if "PROBE:PNG:" in x]
open("guest.png", "wb").write(base64.b64decode("".join(l[:l.index("END")])))
```

The GitHub test page was `https://github.com/va1erian/lazyos` saved with scripts and its
`github.githubassets.com` stylesheets removed (that host is blocked in the sandbox), linking one
`theme.css` = `@primer/primitives` light theme, size and typography CSS + `@primer/css`
`dist/primer.css` from the npm registry. `LAZYOS` and `PAGES` in the source below stand for the
lazyos checkout and that saved page's directory; `include_bytes!` needs them as absolute paths.

### apps/lazyprobe/Cargo.toml

```toml
[package]
name = "lazyprobe"
version = "0.1.0"
edition = "2024"
publish = false

[features]
default = []
parallel = []

[dependencies]
blitz-dom = { workspace = true, default-features = false, features = ["svg", "woff", "floats"] }
blitz-html = { workspace = true }
blitz-paint = { workspace = true }
blitz-traits = { workspace = true }
anyrender = { workspace = true }
anyrender_vello_cpu = { workspace = true }
parley = { workspace = true }
peniko = { workspace = true }
url = { workspace = true }
bytes = { workspace = true }
png = { workspace = true }
image = { workspace = true, features = ["png", "jpeg", "gif", "webp"] }
```

### apps/lazyprobe/src/main.rs

```rust
//! Feasibility probe: render a local HTML file with Blitz (no network, no
//! window, no GPU) and report timings, the way LazyWeb would on LazyOS.
//! Usage: lazyprobe <file.html> <out.png> [width] [scale]
use anyrender::{PaintScene as _, render_to_buffer};
use anyrender_vello_cpu::VelloCpuImageRenderer;
use blitz_dom::DocumentConfig;
use blitz_html::HtmlDocument;
use blitz_paint::paint_scene;
use blitz_traits::net::{Bytes, NetHandler, NetProvider, Request};
use blitz_traits::shell::{ColorScheme, Viewport};
use parley::fontique::{Blob, Collection, CollectionOptions, GenericFamily, SourceCache};
use parley::FontContext;
use peniko::{Color, Fill, kurbo::Rect};
use std::sync::{Arc, Mutex};
use std::time::Instant;

/// Serves file:// sub-resources synchronously from disk.
struct FileNet {
    pending: Mutex<usize>,
    root: std::path::PathBuf,
}
impl NetProvider for FileNet {
    fn fetch(&self, _doc: usize, req: Request, handler: Box<dyn NetHandler>) {
        let url = req.url.clone();
        if let Some(data) = embedded(url.path()) {
            *self.pending.lock().unwrap() += 1;
            return handler.bytes(url.to_string(), Bytes::from_static(data));
        }
        let read = |p: std::path::PathBuf| std::fs::read(&p).ok()
            .or_else(|| std::fs::read(self.root.join(p.strip_prefix("/").ok()?)).ok());
        match url.to_file_path().ok().and_then(read) {
            Some(data) => {
                *self.pending.lock().unwrap() += 1;
                handler.bytes(url.to_string(), Bytes::from(data));
            }
            None => eprintln!("PROBE:MISS:{url}"),
        }
    }
}

const FONTS: [&[u8]; 4] = [
    include_bytes!("LAZYOS/assets/fonts/DroidSans.ttf"),
    include_bytes!("LAZYOS/assets/fonts/DroidSans-Bold.ttf"),
    include_bytes!("LAZYOS/assets/fonts/DroidSerif-Regular.ttf"),
    include_bytes!("LAZYOS/assets/fonts/JetBrainsMono-Regular.ttf"),
];

fn font_context() -> FontContext {
    let mut collection = Collection::new(CollectionOptions { shared: false, system_fonts: false });
    let mut fams = Vec::new();
    for f in FONTS {
        let reg = collection.register_fonts(Blob::new(Arc::new(f) as _), None);
        fams.push(reg[0].0);
    }
    let (sans, serif, mono) = (fams[0], fams[2], fams[3]);
    for g in [GenericFamily::SansSerif, GenericFamily::SystemUi, GenericFamily::UiSansSerif] {
        collection.set_generic_families(g, [sans].into_iter());
    }
    collection.set_generic_families(GenericFamily::Serif, [serif, sans].into_iter());
    collection.set_generic_families(GenericFamily::Monospace, [mono].into_iter());
    FontContext { source_cache: SourceCache::new_shared(), collection }
}


const FX: &str = "LAZYOS/tools/web/fixtures/theoldnet.com";
/// Pages compiled in, so the probe can run as LazyOS's init with no files.
fn embedded(path: &str) -> Option<&'static [u8]> {
    Some(match path {
        "/oldnet/index.html" => include_bytes!("LAZYOS/tools/web/fixtures/theoldnet.com/index.html"),
        "/style.css" => include_bytes!("LAZYOS/tools/web/fixtures/theoldnet.com/style.css"),
        "/images/bg_tile.gif" => include_bytes!("LAZYOS/tools/web/fixtures/theoldnet.com/images/bg_tile.gif"),
        "/images/construction.gif" => include_bytes!("LAZYOS/tools/web/fixtures/theoldnet.com/images/construction.gif"),
        "/images/logo.png" => include_bytes!("LAZYOS/tools/web/fixtures/theoldnet.com/images/logo.png"),
        "/images/photo.jpg" => include_bytes!("LAZYOS/tools/web/fixtures/theoldnet.com/images/photo.jpg"),
        "/images/rainbow.gif" => include_bytes!("LAZYOS/tools/web/fixtures/theoldnet.com/images/rainbow.gif"),
        "/gh/index.html" => include_bytes!("PAGES/gh/index.html"),
        "/gh/theme.css" => include_bytes!("PAGES/gh/theme.css"),
        _ => return None,
    })
}

fn render(html: &str, base: String, root: std::path::PathBuf, width: u32, scale: f64, parallel: bool, tag: &str) -> Vec<u8> {
    let t0 = Instant::now();
    let mut lap = t0;
    let mut mark = |what: &str| {
        let now = Instant::now();
        println!("PROBE:TIME:{tag}:{what}:{}ms", (now - lap).as_millis());
        lap = now;
    };
    let net = Arc::new(FileNet { pending: Mutex::new(0), root });
    let mut doc = HtmlDocument::from_html(
        html,
        DocumentConfig {
            base_url: Some(base),
            net_provider: Some(net.clone() as _),
            font_ctx: Some(font_context()),
            style_threading: if parallel { blitz_dom::StyleThreading::Parallel } else { blitz_dom::StyleThreading::Sequential },
            viewport: Some(Viewport::new(
                (width as f64 * scale) as u32,
                (800.0 * scale) as u32,
                scale as f32,
                ColorScheme::Light,
            )),
            ..Default::default()
        },
    );
    mark("parse");
    doc.as_mut().resolve(0.0);
    mark("style+layout");
    doc.as_mut().resolve(0.0);
    mark("relayout");
    let h = doc.as_ref().root_element().final_layout().size.height as f64;
    let (rw, rh) = ((width as f64 * scale) as u32, (h.clamp(800.0, 3000.0) * scale) as u32);
    let buf = render_to_buffer::<VelloCpuImageRenderer, _>(
        |scene| {
            scene.fill(Fill::NonZero, Default::default(), Color::WHITE, Default::default(),
                &Rect::new(0.0, 0.0, rw as f64, rh as f64));
            paint_scene(scene, doc.as_mut(), scale, rw, rh, 0, 0);
        },
        rw,
        rh,
    );
    mark("paint");
    let mut png_bytes = Vec::new();
    let mut enc = png::Encoder::new(&mut png_bytes, rw, rh);
    enc.set_color(png::ColorType::Rgba);
    enc.set_depth(png::BitDepth::Eight);
    enc.write_header().unwrap().write_image_data(&buf).unwrap();
    mark("png");
    let lit = buf.chunks(4).filter(|p| p[0] < 250 || p[1] < 250 || p[2] < 250).count();
    println!("PROBE:DONE:{tag}:{rw}x{rh}:{}ms:resources={}:nonwhite={lit}", t0.elapsed().as_millis(), net.pending.lock().unwrap());
    png_bytes
}

fn b64(data: &[u8]) -> String {
    const T: &[u8; 64] = b"ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/";
    let mut out = String::new();
    for c in data.chunks(3) {
        let n = (c[0] as u32) << 16 | (*c.get(1).unwrap_or(&0) as u32) << 8 | *c.get(2).unwrap_or(&0) as u32;
        for i in 0..4 {
            out.push(if i <= c.len() { T[(n >> (18 - 6 * i) & 63) as usize] as char } else { '=' });
        }
    }
    out
}

/// As LazyOS's init: render the compiled-in pages, print timings and the
/// old-net screenshot as base64 over serial.
fn init_mode() {
    println!("PROBE:UP");
    let _ = FX;
    let page = |p: &str| std::str::from_utf8(embedded(p).unwrap()).unwrap().to_owned();
    let root = std::path::PathBuf::from("/");
    let png = render(&page("/oldnet/index.html"), "file:///oldnet/index.html".into(), root.clone(), 1000, 1.0, false, "oldnet");
    for line in b64(&png).as_bytes().chunks(76) {
        println!("PROBE:PNG:{}", std::str::from_utf8(line).unwrap());
    }
    println!("PROBE:PNG:END");
    render(&page("/gh/index.html"), "file:///gh/index.html".into(), root.clone(), 1280, 1.0, false, "gh-seq");
    render(&page("/gh/index.html"), "file:///gh/index.html".into(), root.clone(), 1280, 1.0, false, "gh-seq2");
    render(&page("/gh/index.html"), "file:///gh/index.html".into(), root, 1280, 1.0, true, "gh-par");
    println!("PROBE:ALL:PASS");
    loop { std::thread::sleep(std::time::Duration::from_secs(60)); }
}

fn main() {
    let args: Vec<String> = std::env::args().collect();
    if args.len() < 3 {
        return init_mode();
    }
    let path = std::fs::canonicalize(&args[1]).expect("input");
    let width: u32 = args.get(3).and_then(|a| a.parse().ok()).unwrap_or(1280);
    let scale: f64 = args.get(4).and_then(|a| a.parse().ok()).unwrap_or(1.0);
    let parallel = std::env::var("PROBE_PARALLEL").is_ok();
    let html = std::fs::read_to_string(&path).expect("read");
    let base = url::Url::from_file_path(&path).unwrap().to_string();
    let png = render(&html, base, path.parent().unwrap().to_path_buf(), width, scale, parallel, "file");
    std::fs::write(&args[2], png).unwrap();
}
```
