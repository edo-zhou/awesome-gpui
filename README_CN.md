# Awesome GPUI [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> 精选的 GPUI 资源、库、教程、工具和应用列表

[English](README.md) | 中文

[GPUI](https://www.gpui.rs/) 是由 [Zed](https://zed.dev/) 创建者开发的一款混合即时模式与保留模式、GPU 加速的 Rust UI 框架。

## 目录

- [版本与来源说明](#版本与来源说明)
- [官方资源](#官方资源)
- [开发工具](#开发工具)
- [框架与组件库](#框架与组件库)
- [应用基础设施与平台](#应用基础设施与平台)
- [教程](#教程)
- [依赖示例](#依赖示例)
- [应用项目](#应用项目)
- [博客文章](#博客文章)
- [视频](#视频)
- [社区](#社区)

## 版本与来源说明

下表的依赖基线已于 **2026-10-19** 按各项目默认分支的 `Cargo.toml`、锁文件或 package manifest 核对。

GPUI 仍处于 1.0 之前，Rust 类型与源码来源绑定。Zed 官方 `gpui` 与 `gpui-pre`、`gpui-fast`、`bezel-gpui`、`adabraka-gpui`、`gpui-ce` 等替代家族即使 API 相似，也不能直接混用。一个应用的依赖图应只保留一套 GPUI 核心；需要可复现构建时，应把 Git 依赖固定到 commit。

## 官方资源

| 资源 | 说明 | 版本 / GPUI 来源 |
| --- | --- | --- |
| [GPUI](https://github.com/zed-industries/zed/tree/main/crates/gpui) | 位于 Zed 仓库中的官方框架源码。 | crates.io 最新为 [`0.2.2`](https://crates.io/crates/gpui/0.2.2)；Zed `main` 的 manifest 仍写 `0.2.2`，但已经包含大量未发布且有破坏性的变化。 |
| [官方网站](https://www.gpui.rs/) | GPUI 官方网站和入门文档。 | 对应官方 GPUI；部分示例落后于当前 Zed `main`。 |
| [embedded_gpui](https://github.com/zed-industries/embedded_gpui) | 官方实验项目：在原生 GPUI host 中运行受限的 `wasm32-wasip2` GPUI 组件，带类型化 capability 和可选 QuickJS 层。 | 无 Release；workspace `0.1.0`。使用 Zed `gpui-embedded-in-gpui` 分支，锁文件解析为 [`7bc1c05`](https://github.com/zed-industries/zed/commit/7bc1c05d8b30db2b5bd1855847ba5e3b5899863a)。 |

## 开发工具

| 项目 | 说明 | 版本 / GPUI 来源 |
| --- | --- | --- |
| [create-gpui-app](https://github.com/zed-industries/create-gpui-app) | Zed 官方 GPUI 应用脚手架 CLI。 | CLI `0.1.5`；生成项目使用**未固定 commit** 的官方 Zed Git 依赖。仓库最后更新于 2025-04-13。 |
| [gpui-devtools](https://github.com/joris-gallot/gpui-devtools) | 运行时元素选择、盒模型、计算样式与临时样式编辑工具。 | [`0.5.1`](https://github.com/joris-gallot/gpui-devtools/releases/tag/v0.5.1)；使用 `gpui-pre 0.3.6` 和 `inspector` feature。 |
| [GPUI Storybook](https://github.com/stayhydated/gpui-storybook) | 组件画廊、类型化 controls、场景、视觉基线、帧预算和 MCP live session。 | [`0.7.1`](https://github.com/stayhydated/gpui-storybook/releases/tag/gpui-storybook-v0.7.1)；固定 `gpui-pre 0.3.9` 与 GPUI Kit `0.7.3`。要求 Rust 1.99。 |
| [GPUI Kit Canvas](https://github.com/JetSquirrel/gpui-kit-canvas) | 在浏览器中拖放设计 GPUI Kit 窗口，并导出给编程 Agent 使用的实现提示。 | 私有 npm package `0.1.0`；**没有 GPUI 运行时依赖**。它面向 GPUI Kit 组件 API，并用本地 Kit checkout 校验组件名。 |

安装脚手架 CLI：

```bash
cargo install create-gpui-app
create-gpui-app --name my-app
```

## 框架与组件库

| 项目 | 说明 | 版本 / GPUI 来源 |
| --- | --- | --- |
| [GPUI Kit](https://github.com/longbridge/gpui-kit) | Longbridge 的分层应用框架：无样式的 `gpui-base`、75+ 个 `gpui-component` 组件、`gpui-kit` facade，以及实验性的 `gpui-shell`。原仓库名为 `longbridge/gpui-component`。 | [`0.7.3`](https://github.com/longbridge/gpui-kit/releases/tag/v0.7.3)；把 `gpui-pre` 家族固定为 `0.3.9`。可选 `fast` feature 使用 `gpui-fast 0.1.7`。 |
| [gpui-fast](https://github.com/longbridge/gpui-fast) | Longbridge 实验性 GPUI fork/拆分版，加入 retained rendering、滚动层 GPU tile 缓存和原生窗口合成。 | [`0.1.9`](https://github.com/longbridge/gpui-fast/releases/tag/v0.1.9)；使用独立的 `gpui-fast-*` 类型体系。GPUI Kit `0.7.3` 当前选择的是 `0.1.7`，不是 `0.1.9`。 |
| [gpui-toolkit](https://github.com/pierreaubert/gpui-toolkit) | 覆盖桌面、移动端、WASM、Python scene wrapper、图表和 3D primitive 的跨平台 UI/可视化工具箱。 | 最新 Release [`0.10.33`](https://github.com/pierreaubert/gpui-toolkit/releases/tag/v0.10.33)；当前 `main` 的多数 manifest 为 `0.10.44`。使用 vendored 的 `sotf-gpui-toolkit-gpui 0.2.3` fork 家族。 |
| [Bezel](https://github.com/crabtalk/bezel) | 快速演进、偏 SwiftUI 风格的组件框架，包含编辑器、终端、图表、WebView、canvas 和环境样式。 | 最新 Release `0.2.12`；当前 `main` 为 `0.2.17`，使用自己的 `bezel-gpui 0.3.19` fork 家族。 |
| [adabraka-ui](https://github.com/Augani/adabraka-ui) | 受 shadcn 启发、包含 80+ 个组件的桌面组件库；上游生态目前将其标为 dormant。 | `adabraka-ui 0.3.9`；依赖 `adabraka-gpui 0.5` fork，锁文件解析为 `0.5.1`。 |
| [GPUIX](https://github.com/remorses/gpuix) | 通过 Node-API 把 React 和 Solid renderer 接到 GPUI，不依赖 Electron 或 WebView。 | `@gpuix/react`、`@gpuix/solid` 与 native package 均为 `0.10.0`；使用 `remorses/zed` 的 `gpuix` 子模块提交 [`2565b8a`](https://github.com/remorses/zed/commit/2565b8a3e33537c3d3f56d0d45f11e50a17e512d)。Adapter 与 native package 必须同版本。 |
| [gpui-scroll](https://github.com/altobellidardo/gpui-scroll) | 平滑滚轮滚动、可自定义的悬浮/占位滚动条（`ScrollableExt`）、滚动驱动的时间线，以及基于 `f64` Fenwick 树的变高虚拟列表（`VirtualList`）；核心为零依赖的 headless 实现，并提供[在线 WASM 演示](https://gpui-scroll.altobellidardo.workers.dev)。 | [`1.0.0`](https://github.com/altobellidardo/gpui-scroll/releases/tag/v1.0.0)；面向官方 `gpui 0.2.2`（`default-features = false` 时可不依赖 GPUI 单独编译核心）。 |
| [gpui-hero](https://github.com/aimen08/gpui-hero) | HeroUI v3 风格的组件库：70+ 个组件（表单、浮层、日期与颜色选择器、表格、菜单、Toast），以及迷你走势图、折线图和环形图，支持亮色与暗色主题。 | 通过 Git 依赖引入（尚未发布到 crates.io）；基于 crates.io 上官方的 [`gpui 0.2.2`](https://crates.io/crates/gpui/0.2.2)。 |

## 应用基础设施与平台

| 项目 | 说明 | 版本 / GPUI 来源 |
| --- | --- | --- |
| [gpui-router](https://github.com/justjavac/gpui-router) | 参考 React Router 的嵌套、动态、通配符及每窗口独立路由。 | [`0.7.0`](https://github.com/justjavac/gpui-router/releases/tag/v0.7.0)；默认使用官方 `gpui 0.2.1`，也可选择 `gpui-pre 0.3.6`。两种后端只能选一个。 |
| [gpui-mobile](https://github.com/itsbalamurali/gpui-mobile) | 实验性的 iOS 与 Android `gpui::Platform` 实现。 | 无 Release；crate `0.1.0`。把官方 Zed GPUI 固定为 [`5688167`](https://github.com/zed-industries/zed/commit/5688167d224b5eca54875d49afb8bfd73a07915a)。许可证为 AGPL-3.0。 |
| [Parallax](https://github.com/xuckless/parallax) | 把 GPUI 应用带到 Android、iOS、Web 和触屏设备上，并持续跟进官方 GPUI。加入从 Flutter 移植的触控、滚动物理和文本输入，全部带动效的现成组件，类 CSS 样式，自定义 WGSL 着色器，毛玻璃与 HDR，嵌在 GPUI 界面下的原生视图，系统原生对话框与选择器，全平台无障碍，以及 `cargo-parallax` 构建工具。 | [`0.8.0`](https://crates.io/crates/parallax/0.8.0)；依赖自己的 `parallax-gpui` fork 系列：官方 [`zed-industries/gpui@322df1c`](https://github.com/zed-industries/gpui/commit/322df1c5c83ffd2ab020cf239ba03cffff71e34e) 加上 Parallax 的补丁。应用只依赖 `parallax` 门面 crate，它以 `parallax::gpui` 重新导出 GPUI。许可证为 Apache-2.0。 |

## 教程

- [gpui-tutorial](https://github.com/hedge-ops/gpui-tutorial) - 涵盖 GPUI 基础知识和如何构建第一个应用的实践教程
- [GPUI Book](https://github.com/MatinAniss/gpui-book) - 介绍创建 GPUI 应用所需概念的电子书
- [GPUI Rendering Docs](https://matinaniss.github.io/gpui-book/rendering/render.html) - GPUI 渲染系统的详细说明

## 依赖示例

需要 crates.io 依赖时，使用已发布的官方快照：

```toml
[dependencies]
gpui = "0.2.2"
```

GPUI Kit 是另一套独立依赖家族：

```toml
[dependencies]
gpui-kit = "0.7.3"
```

如需官方 `main` 尚未发布的功能，请把所有官方 GPUI crate 固定到同一个 Zed commit，不要跟随浮动分支：

```toml
[dependencies]
gpui = { git = "https://github.com/zed-industries/zed", rev = "56934ec0560bce8929025497411de7f5322fb6ca" }
gpui_platform = { git = "https://github.com/zed-industries/zed", rev = "56934ec0560bce8929025497411de7f5322fb6ca" }
```

除非 facade 明确替你选择后端，否则不要把以上依赖示例混在同一个应用中。

## 应用项目

| 应用 | 说明 | GPUI 版本 / 来源 |
| --- | --- | --- |
| [Glim](https://github.com/NeoPanic/Glim) | 可查看 Markdown、PDF、图片、JSON、CSV 和源代码的免费开源 macOS 文件查看器。 | GPUI Kit `0.7.1`，并 patch 到 vendored 的 `gpui-pre 0.3.8`；该快照来自 Zed [`279fe07`](https://github.com/zed-industries/zed/commit/279fe070bb389b79652e52065b2f001edcc0b11b)。 |
| [Zed](https://github.com/zed-industries/zed) | 高性能协作代码编辑器，也是 GPUI 的参考应用。 | 使用同一 Zed 提交内的官方 in-tree GPUI；package manifest 为 `0.2.2`，但 `main` 含未发布 API。 |
| [Waku](https://github.com/egoist/waku) | 面向本地编码智能体的原生桌面工作区。 | `egoist/zed` fork 的 `waku-webview` 分支；锁文件提交 [`f9bad89`](https://github.com/egoist/zed/commit/f9bad8941ea813982d6dfb10c0377ebf7716b3e7)，包含 WKWebView overlay 所需的 layered-scene 支持。 |
| [Oxel](https://github.com/froziiik/Oxel) | 原生 GitHub 和 Git 客户端，支持多账号统一收件箱和离线查看缓存页面。 | [GPUI Kit `1.1.0`](https://github.com/froziiik/Oxel/blob/main/Cargo.toml), [GPUI `0.3.0`](https://github.com/froziiik/Oxel/blob/main/Cargo.lock) (crates.io). |
| [MyXterm](https://github.com/adramelech/MyXterm) | 开源的 SSH、SFTP、串口、RDP 与 VNC 客户端及连接管理器，支持 macOS、Windows 和 Linux（MobaXterm 的替代品）。 | 官方 Zed Git 依赖，固定到 [`46375fb`](https://github.com/zed-industries/zed/commit/46375fbf64574f01dc08fd2d2998aa7bbb7f0377)；package manifest 为 `0.2.2`。 |
| [Loungy](https://github.com/MatthiasGrandl/Loungy) | 应用启动器。 | manifest 使用未固定 commit 的官方 Zed Git 依赖；锁文件解析为 [`894866d`](https://github.com/zed-industries/zed/commit/894866da9478003e77458e7a849353312d4c282c)。 |
| [Helix GPUI](https://github.com/polachok/helix-gpui) | 实验性的 Helix 编辑器 GPUI 实现。 | manifest 使用未固定 commit 的官方 Zed Git 依赖；锁文件解析为 [`0d26beb`](https://github.com/zed-industries/zed/commit/0d26beb91ba751e24ed7c109ab71ff8dfac0d137)。 |
| [GPUI Calculator](https://github.com/kriskw1999/gpui-calculator) | GPUI 计算器应用。 | manifest 使用未固定 commit 的官方 Zed Git 依赖；锁文件解析为 [`5e1aa89`](https://github.com/zed-industries/zed/commit/5e1aa898d4acdf82238bdd477299eb48029a0923)。 |
| [GPUI Counter](https://github.com/derrickpersson/gpui-simple-counter) | 最小计数器示例。 | manifest 使用未固定 commit 的官方 Zed Git 依赖；锁文件解析为 [`f4f72a1`](https://github.com/zed-industries/zed/commit/f4f72a11360ec2c8e99968988c7c802ec1eddb35)。 |
| [GPUI Memory Game](https://github.com/justjavac/gpui-memory-game) | 记忆配对游戏。 | 官方 crates.io `gpui 0.2.1`。 |
| [Hummingbird](https://github.com/hummingbird-player/hummingbird) | 支持 FLAC、MP3、OGG 和 WAV 的轻量音乐播放器。 | `gpui-unofficial 1`，并 patch 到 Hummingbird 自己的 `gpui-unofficial-shim`；不是 Zed 官方 crate。 |
| [PGUI](https://github.com/duanebester/pgui) | PostgreSQL 查询和管理应用。 | 官方 crates.io `gpui 0.2`，另用 `gpui-component 0.5`。 |
| [Vleer](https://github.com/vleerapp/vleer) | 聚合本地、自托管与云端来源的音乐播放器。 | `gpui-ce` / `gpui_ce_platform` fork，固定到 [`d9623fc`](https://github.com/gpui-ce/gpui-ce/commit/d9623fc2b6678a4d466f9fe2e9d5f69a4ad58de4)。 |
| [PoE2 Oracle](https://github.com/mttzzz/poe2-oracle) | Windows 平台的免费《流放之路 2》价格查询与经验值 overlay。 | 官方 Zed Git `gpui` 与 `gpui_platform` 均固定到 [`b54cc1d`](https://github.com/zed-industries/zed/commit/b54cc1d0acc8fe3f7581721ee1195516e7581f9d)，package manifest 为 `0.2.2`。 |
| [SQLly](https://sqlly.app/) | 跨平台 SQL 客户端，提供智能补全与模式智能，支持 PostgreSQL、MySQL、MariaDB、SQL Server、SQLite、DuckDB、Redis 等。 | crates.io 发布版 [`gpui-pre 0.3.9`](https://crates.io/crates/gpui-pre/0.3.9)，另用 `gpui-component 0.7`；闭源。 |
| [Pi GPUI](https://github.com/bytesbay/pi-gpui) | pi 编程智能体的原生桌面应用（目前支持 macOS）：侧边栏会话、会话树、扩展提问在对话中回答、任意语言的插件。 | 官方 crates.io `gpui 0.2.2`（精确锁定，`runtime_shaders`）。 |
| [NearWord](https://nearword.app/?utm_source=awesome_gpui) | 桌面词典。指向屏幕上的任意单词，即使在游戏或扫描版 PDF 中，也能在旁边直接看到释义。支持 Mac 和 Windows。 | [`grishy/gpui-kit`](https://github.com/grishy/gpui-kit)，`gpui-pre` 的 fork。闭源。 |
| [Arcade Music Editor](https://github.com/faithleysath/arcade-music-editor) | 支持 8 键圆形与 6 键六边形径向预览的原生 GPU 加速街机音游谱面编辑器，内置立体声波形时间线、无锁 Symphonia/cpal 音频引擎、BPM 测速与 `.arcproj` 工程包。 | 官方 crates.io `gpui =0.2.2`（`runtime_shaders`）；MIT 开源。 |
| [Clickless](https://github.com/smresponsibilities/clickless) | Rust 编写的键盘驱动指针导航：两字母屏幕网格、Vi 风格 H/J/K/L 自由移动、底层操作系统钩子；Windows 为主，Linux 与 macOS 为实验性支持。 | crates.io 发布版 `gpui-kit 0.6.6`，另用 `gpui-component 0.6.6` 构建设置与实践界面；指针运行时本身使用原生操作系统钩子。 |
| [Glint](https://github.com/shadijhade/glint) | 免费开源的 Windows 文件管理器：毫秒级打开文件夹，列表中直接显示每个文件夹的大小，基于 NTFS 主文件表的即时搜索，一个搜索框同时搜索文件名和内容，并支持快速预览。 | vendored 的 crates.io 版 `gpui-pre 0.3.12` 与 `gpui-pre-windows 0.3.12`，另有来自 `gpui-kit 0.9.1` 的 `gpui-base 0.9.1` 与 `gpui-component 0.9.1`，均通过 `[patch.crates-io]` 打补丁；每处改动及其原因见 [`docs/gpui/VENDOR.md`](https://github.com/shadijhade/glint/blob/master/docs/gpui/VENDOR.md)。 |
| [Shuffle](https://github.com/WizenPainter/shuffle) | 免费开源的 macOS 文件管理器，支持标签页、分屏、模糊搜索命令面板、文件预览和 SFTP 服务器。 | 官方 crates.io `gpui 0.2.2`；MIT 许可。 |
| [RustTake](https://github.com/ShiroKSH/RustTake) | Windows 录屏工具，可回溯保存最近 30 秒的画面，逐帧编辑并在本地遮盖敏感文字，支持导出 GIF 和 MP4。 | 使用 crates.io 官方发布的 [`gpui` 和 `gpui_platform`](https://github.com/ShiroKSH/RustTake/blob/v0.1.0/Cargo.toml#L19-L20)，版本均固定为 `0.3.0`。 |
| [NuPrint](https://github.com/wapenshaw/nuprint) | 在 Windows、macOS 和 Linux 上把便签、图片和 PDF 页面打印到便携蓝牙热敏打印机，并提供逐点精确的纸张预览。 | crates.io 发布版 `gpui-kit 0.13.0`（默认 `gpui-pre 0.3.16` 后端），另用 `gpui-component 0.13.0`；MIT 许可。 |
| [KChess](https://github.com/ketansingrole/KChess) | 适用于 macOS、Windows 和 Linux 的桌面国际象棋应用：与 Stockfish 对弈或在 Lichess 上下棋，用 Stockfish 复盘对局，并通过谜题训练。 | GPUI Kit `=1.0.0`（crates.io），patch 为 vendored 的官方 `gpui 0.3.0` 与 `gpui-component 1.0.0`，附有文档说明的 KChess 补丁（[`vendor/`](https://github.com/ketansingrole/KChess/tree/main/vendor)）。 |
| [tether](https://github.com/p1e2r/tether) | 自托管的远程桌面，RustDesk 的替代品，支持 macOS、Windows 和 Linux，带网页控制台、用户账户和单点登录；MIT 许可。 | 官方 crates.io `gpui 0.3.0`，加上 `gpui-kit 1.0.0` 和 `gpui-kit-material 0.7`。 |
| [BoltTorrent](https://github.com/Piwqust/BoltTorrent) | 开源的 Windows 与 macOS BitTorrent 客户端：基于 rqbit 的引擎，两种界面可选（大数字看板或 qBittorrent 风格的表格），兼容 qBittorrent 的 Web UI 与 WebAPI，另有 RSS 与搜索。 | crates.io 发布版 `gpui-kit 1.0.0`（默认特性），由其引入官方 crates.io `gpui 0.3.0` 与 `gpui_platform 0.3.0`；Apache-2.0 开源。 |
| [DeepL Rust](https://github.com/Piwqust/deepl-rust) | 非官方的 DeepL 桌面客户端，以 Windows 为主，另有 macOS（测试版）与 Linux 构建：翻译、DeepL Write、文档翻译、Ctrl+C+C 弹窗以及截取屏幕区域翻译，使用你自己的 DeepL 账号登录（无需 API key）。 | crates.io 发布版 `gpui-kit 0.12.0`，基于 `gpui-pre 0.3.15`（macOS 上启用 `runtime_shaders`）；`gpui-pre-windows 0.3.15` 以 vendored 方式通过 `[patch.crates-io]` 打补丁，使 `GPUI_RENDERER=software` 选用 WARP，改动说明见 [`vendor/README.md`](https://github.com/Piwqust/deepl-rust/blob/main/vendor/README.md)。MIT 开源。 |
| [YAMS Analyzer](https://github.com/Leonezz/media-server/tree/master/analyzer/gpui) | 在 macOS 和 Linux 上分析录制文件与直播流，对照参考帧和时间戳，从编码字段追到原始比特。 | [`gpui-kit 0.13.0`](https://github.com/Leonezz/media-server/blob/de9b6ca96c5779d23fd5c84947f2192f98e8f9e0/Cargo.toml#L149) 使用 `gpui-pre 0.3.16`，通过 `component` 特性引入 `gpui-component`。 |
| [Ugot](https://github.com/WizenPainter/ugot) | 免费开源的 macOS 邮件客户端（Windows 和 Linux 为测试版）：将 Gmail、Outlook、iCloud 和任意 IMAP 账户集中在一个收件箱，以键盘操作为主。 | 官方 crates.io `gpui 0.3.0` 与 `gpui-kit 1.1.0`；AGPL-3.0 许可。 |
| [VioletTerm](https://github.com/CNVioletTech/VioletTerm) | 跨平台开源 SSH / SFTP / Telnet / 串口 / RDP 桌面终端与服务器管理工具，支持 macOS 与 Windows，内置双栏 SFTP、免 Agent Linux 实时监控、端口转发、离线优先 AI 运维助手与可选自建端到端加密云同步服务端。 | 官方 crates.io `gpui =0.3.0` 与 `gpui_platform =0.3.0`（`font-kit`、`runtime_shaders`），另用 `gpui-component =1.1.0`；GPL-3.0 开源。 |
| [Quark](https://github.com/anxkhn/quark) | 使用 Rust 与 Zed 的 GPUI 构建的原生编程智能体，拥有自己的 GPU 渲染窗口；以单个 32 MB 二进制文件发布，内置七个工具，支持可分支的对话线程，智能体核心精简。 | manifest 使用未固定 commit 的官方 Zed Git `gpui` 与 `gpui_platform` 依赖，仓库未提交锁文件；GPL-3.0 许可。[项目主页](https://labs.anaskhan.me/quark)。 |

## 博客文章

- [Ownership and Data Flow in GPUI](https://zed.dev/blog/gpui-ownership) - 介绍 GPUI 的所有权、模型和事件收发
- [Why the big rewrite?](https://zed.dev/blog/why-the-big-rewrite) - 介绍 GPUI 转向类 Tailwind API 的原因
- [非官方文档](https://github.com/Himasnhu-AT/GPUI-docs-unofficial) - 社区维护的 GPUI 非官方文档

## 视频

- [Second look at the Rust GPUI framework from Zed! Featuring web-sockets](https://www.youtube.com/watch?v=WQt4ur7fcd0) - 包含 WebSocket 功能演示的 GPUI 探索视频

## 社区

- [Zed Discussions](https://github.com/zed-industries/zed/discussions) - GPUI 与 Zed 的 GitHub 讨论区
- [Reddit Discussion](https://www.reddit.com/r/rust/comments/11hu1sc/gpui_ui_framework_from_the_makers_of_zed/) - Reddit 上的 GPUI 讨论

## 贡献

欢迎贡献！请阅读[贡献指南](CONTRIBUTING.md)了解如何开始。

## 许可证

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0)

在法律允许的范围内，本作品的编译者已放弃对此作品的所有版权及相关或邻接权利。
