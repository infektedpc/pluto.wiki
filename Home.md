# Pluto

Pluto is a web browser written from scratch in Rust. No Mozilla code, no
Google code, no Apple code — no Servo, no Chromium, no WebKit. Every line
of the engine is written originally for Pluto: its own HTML tokenizer and
WHATWG tree builder, its own CSS parser and cascade, its own layout,
paint, networking, JavaScript bindings, and IPC.

## Goals

- **Fast.** Pages render through a wgpu display list with glyph and
  image atlases, style and layout run in parallel where the design
  allows, and the network layer pools connections per origin. The bar
  for "done" on real sites is 60+ FPS scrolling and clicking.
- **Robust.** The parser recovers from malformed HTML the way the
  WHATWG spec says to (it passes 99.6% of the html5lib corpus);
  a failed fetch renders an error page, never a blank window; a
  renderer that dies must not take the browser with it.
- **Rust, end to end.** Memory safety from the language, not from a
  sandbox bolted on afterwards — and then a sandbox anyway (see
  Security below).
- **Independent.** Pluto shares no code with Google, Apple, or Mozilla
  projects. It builds on Rust libraries (hyper, rustls, rquickjs,
  wgpu, taffy, cosmic-text, libcosmic) and on web standards text —
  never on another browser's code.

## Status

M1 ("Hello, example.com") is done and M4 (JavaScript) is done; M2
(real-world CSS) is nearly done. Wikipedia's homepage loads and renders
in Pluto on real hardware. The current work is Stage 9: the security
model (origin type, CORS, HSTS, HTTPS-only, renderer process split).
Last verified full run: **375/375 tests green** (`cargo test
--workspace`).

## Building and running

```sh
git clone https://github.com/infektedpc/pluto.git
cd pluto
cargo run -p pluto-browser
```

- Toolchain: stable **Rust 1.99+** (`cargo` on `PATH`; install via
  https://rustup.rs). The first build downloads the dependency tree
  including the libcosmic git pin — allow a few minutes and a network
  connection.
- System libraries: the libcosmic / Wayland / X11 stack. If a build
  error names a missing system library, that is the one to install.
- No libclang needed: `pluto-js` uses rquickjs with pre-generated
  bindings. No gstreamer needed yet: there is no media playback.
- The window opens with a nav bar (Back / Forward / Reload / URL /
  Go), a status line, and a viewport that loads `https://example.com`
  on startup. Type a URL and press Go (a bare host works:
  `example.com` becomes `https://example.com`).

Window frame flags (note the `--` separating cargo's args from
Pluto's):

```sh
cargo run -p pluto-browser -- --csd   # force the libcosmic frame
cargo run -p pluto-browser -- --ssd   # force the window manager's frame
```

By default the window manager draws the frame where it provides one
(KDE, Xfce, sway, …) and libcosmic draws it where it doesn't (GNOME).
Only one frame is ever drawn.

### Version pins (read before "upgrading" anything)

The workspace pins one version of every shared crate: **libcosmic
rev `ecc5fe4`, wgpu 28, cosmic-text 0.19, taffy 0.15** — the versions
that libcosmic pin's iced itself uses. If any crate drifted to a
second major version, the `wgpu::Device` from libcosmic would no
longer be the same type `pluto-paint` sees. The window opens at the
default 1024x768 (this libcosmic pin has no `Settings::size()`).

### Portability floor

Pluto must never assume more than **2 bind groups** — Haswell
(Intel HD 4600 / Mesa ANV) caps `max_bind_groups` at 2, and a
3-group pipeline layout panics at creation there. Every pipeline
is built to fit in two groups.

## Architecture

| Layer | Crates | What it does |
| --- | --- | --- |
| Shell & presentation | `pluto-browser` (libcosmic / iced + wgpu) | Nav bar, status line, tab shell; the page renders into a GPU texture through an `iced::widget::Shader` viewport |
| Networking | `pluto-net` (hyper + rustls) | One shared client, per-origin scheduler, streaming bodies, mixed-content gate, redirect audit, CORS, HSTS |
| Parsing & DOM | `pluto-html` | Pluto's own WHATWG tokenizer + tree builder into a slotmap-arena DOM; streaming parser with a preload scanner |
| Styling | `pluto-css` (winnow) | Stylesheet parser, compound selectors, specificity, full cascade sort (incl. `!important` and `@layer`), UA stylesheet |
| Layout & text | `pluto-layout` (taffy + cosmic-text) | Taffy tree with cosmic-text shaping; parallel pre-shaping, serial taffy with pure-arithmetic measure |
| GPU rendering | `pluto-paint` (wgpu + swash) | Display lists (quads, glyphs, images, rounded rects, shadows) with clip chains, glyph/colour atlases, damage rects |
| Scripting | `pluto-js` (rquickjs) | One JS realm per tab on the tab's event loop, hand-written DOM bindings on generational `DomKey` handles |
| IPC | `pluto-ipc` (postcard) | Versioned protocol between the browser process and renderer processes/workers; display lists travel over IPC, not frames |

Data flow: `Go pressed → worker starts navigation (old epoch
cancelled) → pluto-net Scheduler::submit → pluto-html parse → Dom →
pluto-css cascade → pluto-layout tree → pluto-paint DisplayList →
viewport prepare + render`. JS mutates the DOM through bindings,
which sets dirty bits and drives re-style → re-layout → re-paint.

See `ARCHITECTURE.md` in the repo for the full write-up.

## Roadmap

- **M1 — "Hello, example.com"** (done): end-to-end static page;
  example.com renders as a centered container + heading + paragraph
  + link.
- **M2 — Real-world CSS** (nearly done): selectors, specificity, UA
  stylesheet, external `<link>` CSS, grid, border-radius, box-shadow,
  overflow/scroll, hit-testing, clickable links, history. Done =
  click/scroll at 60+ FPS on real static sites (info.cern.ch,
  Hacker News, Rust docs).
- **M3 — Images + multi-tab shell**: PNG/JPEG/WebP/GIF to wgpu
  texture atlases, `<img>` intrinsic sizing, background-image;
  TabState per tab, favicons, `<title>`, loading progress.
- **M4 — JavaScript** (done): rquickjs AsyncRuntime, per-tab event
  loop, script order, window/document/Element/EventTarget/fetch
  bindings, dirty-subtree re-layout. Done = counters, accordions,
  and fetch-JSON loaders work live.
- **M5 — Forms, storage, process isolation**: `<input>` /
  `<textarea>` / `<button>`, GET/POST, caret/selection/focus;
  cookies + localStorage/sessionStorage on disk; multi-process
  sandboxing (renderer = the same binary re-executed with
  `--renderer`). Done = logins persist, hung tabs close cleanly.
- **M6 — Modern CSS**: custom properties, `@media` (incl.
  prefers-color-scheme synced with the libcosmic theme),
  `@font-face`, calc()/clamp(); absolute/fixed/sticky, z-index,
  transforms, opacity; transitions / `@keyframes` on the wgpu
  clock.
- **M7 — HTML5 tree construction + vector graphics**: the WHATWG
  tree builder already landed in Stage 6; remaining is inline SVG
  and 2D canvas.
- **M8 — Audio, video, real-time APIs**: symphonia + rav1d /
  openh264, cpal audio, frames to wgpu textures; History,
  Mutation/Resize/IntersectionObserver, WebSockets.
- **M9 — DevTools**: DOM + computed box-model overlays, rquickjs
  REPL console, network waterfall.
- **M10 — Security + polish**: SOP, CORS preflight, CSP,
  HTTPS-only, seccomp sandboxing; bookmarks, history search,
  downloads, find-in-page, zoom; EasyList-compatible native
  blocker, built in rounds — basic request blocking first, then
  cosmetic filtering, then advanced rules (scriptlets, redirects,
  anti-circumvention).
- **M11 — Built-in WireGuard VPN**: a `pluto-vpn` crate under
  pluto-net; all traffic and DNS through the tunnel when on, fail
  closed if the tunnel drops; toggle in the bottom-right of the
  loading status bar.
- **M12 — Porn mode**: the private mode — it replaces
  incognito/private entirely. Activation relaunches the browser
  with the VPN on and an ephemeral profile (nothing saved, all
  wiped on exit); videos auto-mute on load; the blocker runs with
  a special porn ad-blocking list; a panic key combo throws up a
  fake spreadsheet or a fake Zoom call; the homepage is a grid of
  the top 20 adult sites; the titlebar reads "PornBrowser" until
  the mode is switched off.

## APIs

Pluto is built as a Cargo workspace of libraries with a thin shell
binary. Depend on the crates you need; the shell (`pluto-browser`)
is the only binary. All crates are version `0.1.0`, license
`MIT OR Apache-2.0`.

### pluto-html — parsing and the DOM

```rust
use pluto_html::{parse, Dom};

// Parse a whole document. Recovers from malformed HTML per WHATWG.
let dom: Dom = parse("<h1>Hello</h1><p>World</p>");

// Parse with diagnostics (quirks mode, parse errors, sink stats).
let out = pluto_html::parse_detailed(html);

// Parse a fragment (innerHTML-style), with a context element.
let frag = pluto_html::parse_fragment(html, context_node);
```

`Dom` is a slotmap arena: nodes are addressed by generational
handles, never by reference-counted pointers. `NodeKind` covers
elements, text, comments, and the document; `MutationRecord` /
`DirtySet` report what changed so layout can do incremental work.
The streaming `Parser` (`pluto_html::streaming`) feeds bytes in and
emits parse events, pausing at scripts; the preload scanner
(`pluto_html::scanner::scan`) discovers subresources early.

### pluto-css — stylesheets, selectors, cascade

```rust
use pluto_css::Stylesheet;

// Parse CSS text. Never fails outright: malformed rules are skipped
// and recorded in `sheet.errors`.
let sheet = Stylesheet::parse("p { color: red; }");
let ua = Stylesheet::ua(); // the built-in UA stylesheet

// Selectors: specificity is (id, class, element).
let sel = /* a parsed Selector */;
let (a, b, c) = sel.specificity();
let hits = sel.matches("p", None, &["intro"]);
```

The cascade sorts every declaration into a `CascadeKey`
(origin, layer order, specificity, `!important`, inline) so the
winner is a total order, not a pile of special cases. Supported so
far: compound selectors, combinators, `:hover` / `:active` /
`:focus`, `@media`, `@layer`, `@font-face`, `@keyframes`,
`calc()`/`clamp()` groundwork, and the properties in
`KNOWN_PROPERTIES`.

### pluto-layout — the box tree

```rust
use pluto_layout::LayoutTree;

// Lay out `dom` with `sheet` in a viewport of the given size.
// The parsed UA stylesheet is always applied underneath `sheet`.
// Positions come back in page coordinates.
let tree = LayoutTree::build(&dom, &sheet, 1024.0, 768.0)?;

// With dynamic pseudo-class state (:hover / :active / :focus).
let tree = LayoutTree::build_with_state(&dom, &sheet, 1024.0, 768.0, &state)?;
```

`LayoutTree` holds the positioned boxes in document order.
Re-layout reuses the retained tree's `FontSystem` (a fresh one
costs ~1.5 s of font scanning) and supports dirty-subtree
re-layout for JS-driven changes. `ComputedStyle` is shared by
`Arc`; `em` resolves in style, `%`/`auto`/`vh` in layout.

### pluto-paint — display lists and the renderer

```rust
use pluto_paint::{DisplayList, DisplayItem};

// Build a display list from the laid-out tree (quads, glyphs,
// images, rounded rects, shadows, clips). Lists are owned,
// serialisable, and validated: at most 100,000 items, 1,000,000
// glyphs, 64 MiB of resources; coordinates are clamped.
let list = DisplayList(vec![DisplayItem::FillRect { /* … */ }], damage);

// The renderer owns the wgpu pipelines (≤ 2 bind groups, always).
let renderer = pluto_paint::renderer::PaintRenderer::new(&device, format);
```

Glyphs go through a `GlyphAtlas` (LRU, with a separate colour
atlas for emoji); images through `ResourceTable` keyed by
`ResourceId`. `prepare` uploads what changed for the frame,
`render` draws it; a `DamageRect` on the list limits the work to
what moved.

### pluto-net — the privileged network service

Networking is a browser-side service, not an HTTP client. There is
one shared hyper-util client (6 idle connections per host, 90 s
idle timeout, 10 s connect timeout) and one shared rustls config
(ALPN `[h2, http/1.1]`, session resumption, early data off).

```rust
use pluto_net::{ResourceLoader, HttpsClient};

// Simple fetch: bodies are streamed, with byte caps (50 MiB for
// images, 10 MiB otherwise) and gzip/deflate decoding.
let loader = ResourceLoader::new();
let resp = loader.fetch("https://example.com").await?;

// Scheduled fetch: dedup with fan-out, 6 in-flight per origin,
// 64 total, queue cap 256; cancellation by navigation epoch.
let scheduler = /* Arc<Scheduler> */;
let mut events = scheduler.submit(request, cancel_token).await;
// `events` yields ResourceEvent::{Headers, Chunk, Done, Cancelled}
```

Security pieces live here too: `HstsStore` and `HttpsOnly`
(HTTPS upgrade, fatal TLS errors on HSTS hosts), the CORS
`PreflightCache`, `ReferrerPolicy` / `ReferrerContext`, the
mixed-content gate, and the redirect audit (303 followed,
https→http downgrades refused, non-http(s) schemes rejected).
`Set-Cookie` is stripped before bytes reach the renderer.

### pluto-js — the JS engine and event loop

```rust
use pluto_js::{engine::JsEngine, realm::RealmConfig};

// One realm per tab, on the tab's worker thread. 5 s script
// budget, 256 MiB memory limit, interrupt handler.
let engine = JsEngine::new(&config)?;
engine.set_dom_host(Box::new(host));       // DomKey-backed DOM access
engine.set_fetch_backend(fetch_backend);   // promise-over-task fetch

// Scripts: parser-blocking / defer / async / module queues,
// document.write, fragment-parse inert scripts.
```

Bindings are hand-written (window / document / Element /
EventTarget / fetch) — no WebIDL codegen. JS wrappers hold only
generational `DomKey` integers, validated on every crossing, so a
stale key is a null/no-op, never a use-after-free. The event loop
is the HTML event loop: task queues per source, microtasks drained
fully each turn, rendering only at a rendering opportunity, rAF at
60 Hz. `TabJs` drives a tab's turns; the bytecode cache
(`BytecodeCache`, 8 MiB LRU, modules only) skips re-parsing.
Cross-origin `fetch()` is rejected before the network (CORS is
M5, CSP is M10).

### pluto-ipc — the browser/renderer protocol

```rust
use pluto_ipc::{encode_message, decode_message, Origin};

// PROTOCOL_VERSION = 4. Messages are postcard-encoded.
let bytes = encode_message(&msg);
let msg: BrowserToRenderer = decode_message(&bytes)?;

// A command channel per renderer process.
let (tx, rx) = pluto_ipc::command_channel();
```

`Origin` is a real type — `Tuple { scheme, host, port }` with
default-port normalisation (`https://example.com:443` is the same
origin as `https://example.com`), plus opaque origins.
`ResourceRequest` carries `request_id`, `tab_id`, `epoch`, `url`,
`destination`, `priority`, `mode` (incl. CORS), and `credentials`;
`ResourceEvent` streams the reply back. The renderer is the same
binary re-executed with `--renderer`; a malformed message from a
renderer is treated as a compromise and the renderer is killed.
`pluto-browser::renderer_process` owns spawning, liveness, and
the sandbox hook.

### pluto-browser — the shell

```rust
// The whole browser. Usually you just run the binary.
pluto_browser::run()
```

`PlutoBrowser` is the libcosmic application: `Message::Navigate`
/ `Back` / `Forward` / `Reload`, `UrlChanged`, `RendererReady`,
`RendererEvent`, `ViewportResized`. The shell owns the nav bar,
status line, history stack, and the viewport widget; per-tab work
runs on worker threads (one JS realm per tab) and talks to the
shell over `pluto-ipc`.

## Security model

Pluto's security is a spine, not a checklist item: a real `Origin`
type with per-document origins; CORS in `pluto-net` (preflight,
credentials modes, opaque filtering, redirect tainting); an HSTS
store and HTTPS-only mode; a referrer policy
(`no-referrer-when-downgrade` by default); a mixed-content gate
(CORS-mode and srcset images block, they don't upgrade); a
redirect audit; `Set-Cookie` stripped before the renderer; and a
renderer process split with a sandbox hook (seccomp-bpf and
namespaces on Linux). The guard always lands in the same milestone
as the feature it guards. Still to come: the cookie jar and storage
partitioning (M5), the CSP engine and the native blocker (M10),
and download safety (M10).

## Contributing

Pluto is developed in research-then-apply stages: a stage is
researched first (report + recommendations), then applied with the
recommendations in priority order. A few standing rules:

- Run the full workspace suite before pushing:
  `cargo test --workspace` — every round, not just the changed
  code. Push after each completed step, one step at a time.
- Every line is original Pluto code. Concepts from research and
  spec text are fine; code from other browsers' codebases is not.
- Keep the version pins (libcosmic rev, wgpu, cosmic-text, taffy)
  — unpinning moves the GPU types under the paint code.
- Never run a blanket `cargo fmt`: the workspace is fmt-dirty
  vs local rustfmt by history, and a blanket format would drown
  real diffs.
- Never assume more than 2 bind groups (Haswell is the floor).
- The sandbox has no GPU, so device-level checks are proven by
  tests that parse/validate shaders and layouts, and by running
  Pluto on real hardware.
