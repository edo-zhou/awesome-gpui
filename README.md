# Awesome GPUI [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of GPUI resources, libraries, tutorials, tools, and applications

English | [中文](README_CN.md)

[GPUI](https://www.gpui.rs/) is a hybrid immediate- and retained-mode, GPU-accelerated UI framework for Rust developed by the creators of [Zed](https://zed.dev/).

## Contents

- [Version and source notes](#version-and-source-notes)
- [Official resources](#official-resources)
- [Development tools](#development-tools)
- [Frameworks and component libraries](#frameworks-and-component-libraries)
- [Application infrastructure and platforms](#application-infrastructure-and-platforms)
- [Tutorials](#tutorials)
- [Dependency examples](#dependency-examples)
- [Applications](#applications)
- [Blog posts](#blog-posts)
- [Videos](#videos)
- [Community](#community)

## Version and source notes

Dependency baselines below were checked against each project's default-branch `Cargo.toml`, lockfile, or package manifest on **2026-10-19**.

GPUI is pre-1.0 and its Rust types are source-specific. The official `gpui` crate and alternative families such as `gpui-pre`, `gpui-fast`, `bezel-gpui`, `adabraka-gpui`, and `gpui-ce` are not interchangeable even when their APIs look similar. Keep one GPUI core family in an application's dependency graph, and pin Git dependencies to a commit when reproducibility matters.

## Official resources

| Resource | Description | Version / GPUI source |
| --- | --- | --- |
| [GPUI](https://github.com/zed-industries/zed/tree/main/crates/gpui) | The official framework source inside the Zed repository. | crates.io [`0.2.2`](https://crates.io/crates/gpui/0.2.2); Zed `main` still declares `0.2.2` but contains substantial unreleased and breaking changes. |
| [Official website](https://www.gpui.rs/) | GPUI's official website and introductory documentation. | Documents official GPUI; some examples lag behind current Zed `main`. |
| [embedded_gpui](https://github.com/zed-industries/embedded_gpui) | Official experimental host for sandboxed `wasm32-wasip2` GPUI components, with typed capabilities and an optional QuickJS layer. | No release; workspace `0.1.0`. Uses Zed branch `gpui-embedded-in-gpui`, resolved to [`7bc1c05`](https://github.com/zed-industries/zed/commit/7bc1c05d8b30db2b5bd1855847ba5e3b5899863a). |

## Development tools

| Project | Description | Version / GPUI source |
| --- | --- | --- |
| [create-gpui-app](https://github.com/zed-industries/create-gpui-app) | Official CLI that scaffolds a GPUI application. | CLI `0.1.5`; generated projects use an **unpinned** official Zed Git dependency. Last repository update: 2025-04-13. |
| [gpui-devtools](https://github.com/joris-gallot/gpui-devtools) | Runtime element picker, box-model inspector, computed styles, and temporary style editing. | [`0.5.1`](https://github.com/joris-gallot/gpui-devtools/releases/tag/v0.5.1); `gpui-pre 0.3.6` with the `inspector` feature. |
| [GPUI Storybook](https://github.com/stayhydated/gpui-storybook) | Component gallery, typed controls, scenarios, visual baselines, frame budgets, and MCP-driven live sessions. | [`0.7.1`](https://github.com/stayhydated/gpui-storybook/releases/tag/gpui-storybook-v0.7.1); pins `gpui-pre 0.3.9` and GPUI Kit `0.7.3`. Requires Rust 1.99. |
| [GPUI Kit Canvas](https://github.com/JetSquirrel/gpui-kit-canvas) | Browser-based drag-and-drop designer that exports implementation prompts for GPUI Kit. | Private npm package `0.1.0`; **no GPUI runtime dependency**. Targets GPUI Kit's component API and validates names against a local Kit checkout. |

Install the scaffold CLI with:

```bash
cargo install create-gpui-app
create-gpui-app --name my-app
```

## Frameworks and component libraries

| Project | Description | Version / GPUI source |
| --- | --- | --- |
| [GPUI Kit](https://github.com/longbridge/gpui-kit) | Longbridge's layered application framework: `gpui-base`, 75+ styled `gpui-component` components, the `gpui-kit` facade, and the experimental `gpui-shell`. Formerly published from `longbridge/gpui-component`. | [`0.7.3`](https://github.com/longbridge/gpui-kit/releases/tag/v0.7.3); pins the `gpui-pre` family to `0.3.9`. Optional `fast` feature uses `gpui-fast 0.1.7`. |
| [gpui-fast](https://github.com/longbridge/gpui-fast) | Experimental Longbridge GPUI fork/extraction with retained rendering, scroll-layer GPU tile caching, and native window composition. | [`0.1.9`](https://github.com/longbridge/gpui-fast/releases/tag/v0.1.9); its own `gpui-fast-*` type universe. GPUI Kit `0.7.3` currently selects `0.1.7`, not `0.1.9`. |
| [gpui-toolkit](https://github.com/pierreaubert/gpui-toolkit) | Cross-platform UI and visualization toolkit spanning desktop, mobile, WASM, Python scene wrappers, charts, and 3D primitives. | Latest release [`0.10.33`](https://github.com/pierreaubert/gpui-toolkit/releases/tag/v0.10.33); current `main` manifests are mostly `0.10.44`. Uses the vendored `sotf-gpui-toolkit-gpui 0.2.3` fork family. |
| [Bezel](https://github.com/crabtalk/bezel) | Fast-moving, SwiftUI-lean component framework with editors, terminal, charts, WebView, canvas, and environment-driven styling. | Latest release `0.2.12`; current `main` is `0.2.17` and uses its own `bezel-gpui 0.3.19` fork family. |
| [adabraka-ui](https://github.com/Augani/adabraka-ui) | shadcn-inspired desktop component library with 80+ components. The upstream ecosystem currently marks it dormant. | `adabraka-ui 0.3.9`; depends on the `adabraka-gpui 0.5` fork (lockfile resolves `0.5.1`). |
| [GPUIX](https://github.com/remorses/gpuix) | React and Solid renderers for GPUI through Node-API, without Electron or a WebView. | `@gpuix/react`, `@gpuix/solid`, and native package `0.10.0`; uses the `remorses/zed` `gpuix` submodule at [`2565b8a`](https://github.com/remorses/zed/commit/2565b8a3e33537c3d3f56d0d45f11e50a17e512d). Adapter and native package versions must match. |
| [gpui-scroll](https://github.com/altobellidardo/gpui-scroll) | Smooth wheel scrolling, customizable overlay/reserved scrollbars (`ScrollableExt`), scroll-driven timelines, and `f64` Fenwick-tree variable-height virtualization (`VirtualList`), with a zero-dependency headless core and [live WASM demos](https://gpui-scroll.altobellidardo.workers.dev). | [`1.0.0`](https://github.com/altobellidardo/gpui-scroll/releases/tag/v1.0.0); targets official `gpui 0.2.2` (`default-features = false` compiles the core without GPUI). |
| [gpui-hero](https://github.com/aimen08/gpui-hero) | HeroUI v3-style component library: 70+ components (forms, overlays, date and color pickers, tables, menus, toasts) plus sparkline, line and donut charts, in light and dark themes. | Git dependency (not yet on crates.io); built on the official [`gpui 0.2.2`](https://crates.io/crates/gpui/0.2.2) from crates.io. |

## Application infrastructure and platforms

| Project | Description | Version / GPUI source |
| --- | --- | --- |
| [gpui-router](https://github.com/justjavac/gpui-router) | Nested, dynamic, wildcard, and per-window routing inspired by React Router. | [`0.7.0`](https://github.com/justjavac/gpui-router/releases/tag/v0.7.0); defaults to official `gpui 0.2.1`, or optionally `gpui-pre 0.3.6`. Select exactly one backend. |
| [gpui-mobile](https://github.com/itsbalamurali/gpui-mobile) | Experimental iOS and Android implementation of `gpui::Platform`. | No release; crate `0.1.0`. Pins official Zed GPUI to [`5688167`](https://github.com/zed-industries/zed/commit/5688167d224b5eca54875d49afb8bfd73a07915a). AGPL-3.0 licensed. |
| [Parallax](https://github.com/xuckless/parallax) | Takes GPUI apps to Android, iOS, the web and touchscreens, and keeps up with official GPUI. Adds touch, scroll physics and text input ported from Flutter, ready-made widgets that all animate, CSS-like styling, custom WGSL shaders, glass and HDR, native views under the GPUI UI, the OS's own dialogs and pickers, accessibility on every target, and a `cargo-parallax` build CLI. | [`0.8.0`](https://crates.io/crates/parallax/0.8.0); depends on its own `parallax-gpui` fork family: official [`zed-industries/gpui@322df1c`](https://github.com/zed-industries/gpui/commit/322df1c5c83ffd2ab020cf239ba03cffff71e34e) plus Parallax's patches. Apps depend on the `parallax` facade only, which re-exports it as `parallax::gpui`. Apache-2.0 licensed. |

## Tutorials

- [gpui-tutorial](https://github.com/hedge-ops/gpui-tutorial) - Hands-on walkthrough covering GPUI basics and how to build your first app
- [GPUI Book](https://github.com/MatinAniss/gpui-book) - A book teaching the concepts needed to create a GPUI application
- [GPUI Rendering Docs](https://matinaniss.github.io/gpui-book/rendering/render.html) - Detailed explanation of GPUI's rendering system

## Dependency examples

Use the published official snapshot when you want a registry dependency:

```toml
[dependencies]
gpui = "0.2.2"
```

Use GPUI Kit as a separate dependency family:

```toml
[dependencies]
gpui-kit = "0.7.3"
```

For unreleased official `main` features, pin every official GPUI crate to the same Zed commit rather than following a floating branch:

```toml
[dependencies]
gpui = { git = "https://github.com/zed-industries/zed", rev = "56934ec0560bce8929025497411de7f5322fb6ca" }
gpui_platform = { git = "https://github.com/zed-industries/zed", rev = "56934ec0560bce8929025497411de7f5322fb6ca" }
```

Do not combine these examples in one application unless a facade explicitly selects the backend for you.

## Applications

| Application | Description | GPUI version / source |
| --- | --- | --- |
| [Glim](https://github.com/NeoPanic/Glim) | Free, open-source macOS file viewer for Markdown, PDFs, images, JSON, CSV, and source code. | GPUI Kit `0.7.1`, patched to a vendored `gpui-pre 0.3.8` snapshot of Zed [`279fe07`](https://github.com/zed-industries/zed/commit/279fe070bb389b79652e52065b2f001edcc0b11b). |
| [Zed](https://github.com/zed-industries/zed) | High-performance collaborative code editor and GPUI's reference application. | Official in-tree GPUI at the same Zed commit; package manifest `0.2.2`, with unreleased `main` APIs. |
| [Waku](https://github.com/egoist/waku) | Native desktop workspace for local coding agents. | `egoist/zed` fork, branch `waku-webview`; lockfile commit [`f9bad89`](https://github.com/egoist/zed/commit/f9bad8941ea813982d6dfb10c0377ebf7716b3e7), carrying layered-scene support for WKWebView overlays. |
| [Oxel](https://github.com/froziiik/Oxel) | Native GitHub and Git client with a multi-account inbox and offline access to cached pages. | [GPUI Kit `1.1.0`](https://github.com/froziiik/Oxel/blob/main/Cargo.toml), [GPUI `0.3.0`](https://github.com/froziiik/Oxel/blob/main/Cargo.lock) (crates.io). |
| [MyXterm](https://github.com/adramelech/MyXterm) | Open-source SSH, SFTP, serial, RDP and VNC client and connection manager for macOS, Windows and Linux (a MobaXterm alternative). | Official Zed Git dependency pinned to rev [`46375fb`](https://github.com/zed-industries/zed/commit/46375fbf64574f01dc08fd2d2998aa7bbb7f0377); package manifest `0.2.2`. |
| [Loungy](https://github.com/MatthiasGrandl/Loungy) | Application launcher. | Unpinned official Zed Git dependency; lockfile resolves [`894866d`](https://github.com/zed-industries/zed/commit/894866da9478003e77458e7a849353312d4c282c). |
| [Helix GPUI](https://github.com/polachok/helix-gpui) | Experimental Helix editor implementation. | Unpinned official Zed Git dependency; lockfile resolves [`0d26beb`](https://github.com/zed-industries/zed/commit/0d26beb91ba751e24ed7c109ab71ff8dfac0d137). |
| [GPUI Calculator](https://github.com/kriskw1999/gpui-calculator) | Calculator application. | Unpinned official Zed Git dependency; lockfile resolves [`5e1aa89`](https://github.com/zed-industries/zed/commit/5e1aa898d4acdf82238bdd477299eb48029a0923). |
| [GPUI Counter](https://github.com/derrickpersson/gpui-simple-counter) | Minimal counter example. | Unpinned official Zed Git dependency; lockfile resolves [`f4f72a1`](https://github.com/zed-industries/zed/commit/f4f72a11360ec2c8e99968988c7c802ec1eddb35). |
| [GPUI Memory Game](https://github.com/justjavac/gpui-memory-game) | Memory-matching game. | Official crates.io `gpui 0.2.1`. |
| [Hummingbird](https://github.com/hummingbird-player/hummingbird) | Lightweight music player supporting FLAC, MP3, OGG, and WAV. | `gpui-unofficial 1`, patched to Hummingbird's `gpui-unofficial-shim`; not the official Zed crate. |
| [PGUI](https://github.com/duanebester/pgui) | PostgreSQL database query and management application. | Official crates.io `gpui 0.2` plus `gpui-component 0.5`. |
| [Vleer](https://github.com/vleerapp/vleer) | Music player that connects local, self-hosted, and cloud sources. | `gpui-ce` / `gpui_ce_platform` fork at revision [`d9623fc`](https://github.com/gpui-ce/gpui-ce/commit/d9623fc2b6678a4d466f9fe2e9d5f69a4ad58de4). |
| [PoE2 Oracle](https://github.com/mttzzz/poe2-oracle) | Free price checker and XP overlay for Path of Exile 2 on Windows. | Official Zed Git `gpui` and `gpui_platform`, both pinned to [`b54cc1d`](https://github.com/zed-industries/zed/commit/b54cc1d0acc8fe3f7581721ee1195516e7581f9d); package manifest `0.2.2`. |
| [SQLly](https://sqlly.app/) | Cross-platform SQL client with IntelliSense and schema intelligence for PostgreSQL, MySQL, MariaDB, SQL Server, SQLite, DuckDB, Redis and more. | Published crates.io [`gpui-pre 0.3.9`](https://crates.io/crates/gpui-pre/0.3.9) plus `gpui-component 0.7`; closed source. |
| [Pi GPUI](https://github.com/bytesbay/pi-gpui) | Native desktop app for the pi coding agent (macOS for now): sessions in a sidebar, session tree, inline extension questions, plugins in any language. | Official crates.io `gpui 0.2.2` (exact pin, `runtime_shaders`). |
| [NearWord](https://nearword.app/?utm_source=awesome_gpui) | Desktop dictionary. Point at any word on screen, even in a game or a scanned PDF, and see what it means right next to it. Mac and Windows. | [`grishy/gpui-kit`](https://github.com/grishy/gpui-kit), a fork of `gpui-pre`. Closed source. |
| [Arcade Music Editor](https://github.com/faithleysath/arcade-music-editor) | Native GPU-accelerated rhythm game chart editor for 8-key circular and 6-key hexagonal radial arcade layouts, with waveform timeline, lock-free Symphonia/cpal audio engine, BPM analyzer, and `.arcproj` archives. | Official crates.io `gpui =0.2.2` (`runtime_shaders`); MIT licensed. |
| [Clickless](https://github.com/smresponsibilities/clickless) | Keyboard-driven pointer navigation in Rust: two-letter screen grids, Vi-style H/J/K/L free movement, low-level OS hooks; Windows primary, Linux and macOS experimental. | Official crates.io `gpui-kit 0.6.6` plus `gpui-component 0.6.6` for the settings and practice UI; the pointer runtime itself uses native OS hooks. |
| [Glint](https://github.com/shadijhade/glint) | Free, open-source file explorer for Windows: folders in milliseconds, every folder's size in the list, instant search from the NTFS master file table, one search box for names and contents, and Quick Look. | Vendored crates.io `gpui-pre 0.3.12` and `gpui-pre-windows 0.3.12`, plus `gpui-base 0.9.1` and `gpui-component 0.9.1` from `gpui-kit 0.9.1`, patched through `[patch.crates-io]`; every change and its reason is in [`docs/gpui/VENDOR.md`](https://github.com/shadijhade/glint/blob/master/docs/gpui/VENDOR.md). |
| [Shuffle](https://github.com/WizenPainter/shuffle) | Free, open-source file manager for macOS with tabs, split panes, a fuzzy command palette, file previews and SFTP servers. | Official crates.io `gpui 0.2.2`; MIT licensed. |
| [RustTake](https://github.com/ShiroKSH/RustTake) | Windows screen recorder with a 30-second replay buffer, a frame-by-frame editor and local text masking for GIF and MP4 exports. | Official crates.io [`gpui` and `gpui_platform`](https://github.com/ShiroKSH/RustTake/blob/v0.1.0/Cargo.toml#L19-L20), both pinned to `0.3.0`. |
| [NuPrint](https://github.com/wapenshaw/nuprint) | Prints notes, pictures and PDF pages to pocket Bluetooth thermal printers from Windows, macOS and Linux, with an exact dot-for-dot paper preview. | Official crates.io `gpui-kit 0.13.0` (default `gpui-pre 0.3.16` backend) plus `gpui-component 0.13.0`; MIT licensed. |
| [KChess](https://github.com/ketansingrole/KChess) | Desktop chess app for macOS, Windows and Linux: play Stockfish or on Lichess, review games with Stockfish, and train with puzzles. | GPUI Kit `=1.0.0` (crates.io), patched to vendored official `gpui 0.3.0` and `gpui-component 1.0.0` with documented KChess patches ([`vendor/`](https://github.com/ketansingrole/KChess/tree/main/vendor)). |
| [tether](https://github.com/p1e2r/tether) | Self-hosted remote desktop and RustDesk alternative for macOS, Windows and Linux, with a web console, user accounts and single sign-on; MIT licensed. | Official crates.io `gpui 0.3.0` plus `gpui-kit 1.0.0` and `gpui-kit-material 0.7`. |
| [BoltTorrent](https://github.com/Piwqust/BoltTorrent) | Open-source BitTorrent client for Windows and macOS: an rqbit-based engine, two looks to choose from (big figures or a qBittorrent-style table), a qBittorrent-compatible Web UI and WebAPI, RSS and search. | Published crates.io `gpui-kit 1.0.0` with default features, which bring the official crates.io `gpui 0.3.0` and `gpui_platform 0.3.0`; Apache-2.0 licensed. |
| [DeepL Rust](https://github.com/Piwqust/deepl-rust) | Unofficial DeepL desktop client, Windows first with macOS (beta) and Linux builds: translation, DeepL Write, document translation, a Ctrl+C+C popup and translation of a captured screen area, signed in with your own DeepL account (no API key). | Published crates.io `gpui-kit 0.12.0` on `gpui-pre 0.3.15` (`runtime_shaders` on macOS), with `gpui-pre-windows 0.3.15` vendored and patched through `[patch.crates-io]` so that `GPUI_RENDERER=software` picks WARP; the change is described in [`vendor/README.md`](https://github.com/Piwqust/deepl-rust/blob/main/vendor/README.md). MIT licensed. |
| [YAMS Analyzer](https://github.com/Leonezz/media-server/tree/master/analyzer/gpui) | Inspect recordings and live streams on macOS and Linux, compare frame references and timestamps, and trace codec fields to their original bits. | [`gpui-kit 0.13.0`](https://github.com/Leonezz/media-server/blob/de9b6ca96c5779d23fd5c84947f2192f98e8f9e0/Cargo.toml#L149) with `gpui-pre 0.3.16` and `gpui-component` through the kit's `component` feature. |
| [Ugot](https://github.com/WizenPainter/ugot) | Free, open-source email client for macOS, with Windows and Linux in beta: Gmail, Outlook, iCloud and any IMAP account in one inbox, driven from the keyboard. | Official crates.io `gpui 0.3.0` plus `gpui-kit 1.1.0`; AGPL-3.0 licensed. |
| [VioletTerm](https://github.com/CNVioletTech/VioletTerm) | Open-source cross-platform SSH, SFTP, Telnet, Serial/COM, and RDP desktop terminal for macOS and Windows, with dual-pane SFTP, agentless Linux monitoring, built-in port forwarding, offline-first AI ops assistant, and optional self-hosted E2EE cloud sync. | Official crates.io `gpui =0.3.0` and `gpui_platform =0.3.0` (`font-kit`, `runtime_shaders`) plus `gpui-component =1.1.0`; GPL-3.0 licensed. |
| [Quark](https://github.com/anxkhn/quark) | Native coding agent with its own GPU-drawn window built in Rust on Zed's GPUI. Ships as a single 32 MB binary with seven tools, branchable conversation threads, and a compact agent core. | Unpinned official Zed Git `gpui` and `gpui_platform` dependencies, with no committed lockfile; GPL-3.0 licensed. [Project page](https://labs.anaskhan.me/quark). |

## Blog posts

- [Ownership and Data Flow in GPUI](https://zed.dev/blog/gpui-ownership) - How GPUI ownership, models, and event emission and consumption work
- [Why the big rewrite?](https://zed.dev/blog/why-the-big-rewrite) - Why GPUI moved to its Tailwind-inspired API
- [Unofficial Documentation](https://github.com/Himasnhu-AT/GPUI-docs-unofficial) - Community-maintained unofficial GPUI documentation

## Videos

- [Second look at the Rust GPUI framework from Zed! Featuring web-sockets](https://www.youtube.com/watch?v=WQt4ur7fcd0) - A GPUI exploration featuring WebSocket functionality

## Community

- [Zed Discussions](https://github.com/zed-industries/zed/discussions) - GitHub discussions about GPUI and Zed
- [Reddit Discussion](https://www.reddit.com/r/rust/comments/11hu1sc/gpui_ui_framework_from_the_makers_of_zed/) - Reddit discussion about GPUI

## Contributing

Contributions are welcome! Please read the [contribution guidelines](CONTRIBUTING_EN.md) to get started.

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0)

To the extent possible under law, the compiler of this work has waived all copyright and related or neighboring rights to this work.
