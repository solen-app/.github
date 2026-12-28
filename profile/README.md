<p align="center">
  <img src="https://raw.githubusercontent.com/solen-app/.github/main/profile/assets/banner.svg" width="100%" alt="Solen — Native cross-platform desktop download manager">
</p>

<p align="center">
  <a href="https://solenapp.org"><strong>solenapp.org</strong></a> ·
  <a href="https://solenapp.org/download">Download</a> ·
  <a href="https://solenapp.org/guide">Guide</a> ·
  <a href="https://solenapp.org/plugins">Plugins</a> ·
  <a href="https://solenapp.org/plugins/develop">Plugin Docs</a>
</p>

**Solen** is a free, open-source native desktop download manager written in Rust and rendered on the GPU with GPUI — no Electron, no web wrapper. From a single entry point across macOS, Windows, and Linux, Solen handles multi-track HLS and non-DRM DASH streams (multi-audio, subtitles, keyframe trim, zero-video-traffic subtitle backfill), live recording with sliding-window rewind, HTTP-FLV reconnect and scheduled auto-start, direct files, sequential BitTorrent with built-in stream-while-downloading playback, a unified Media Processing workbench (lossless remux/trim/concat, hardware-accelerated transcoding, and sandboxed `provides.postprocess` plugins), and a native Browse / `⌘K` workspace powered by protocol v3 OS-sandboxed plugins.

**Solen** 是使用 Rust 与 GPUI 原生绘制的免费开源跨平台桌面下载器（覆盖 macOS、Windows 与 Linux）：通过单一入口统一处理多音轨/多字幕 HLS 与非 DRM 网页 DASH 流媒体、关键帧精确裁切与零视频流量补字幕、直播滑窗回看/HTTP-FLV 断流重连与预约开播、普通文件与批量队列、顺序 BT 与直链双主题全格式边下边播、全宽「媒体处理」统一流水线（无损工具箱、硬件加速转码与 `provides.postprocess` 开放沙盒后处理）以及由协议第 3 版三端 OS 沙盒插件驱动的原生「浏览」与 `⌘K` 工作台。

### Repositories · 仓库矩阵

| Repository | Role | Stack & License |
|---|---|---|
| [**`solen`**](https://github.com/solen-app/solen) | Core desktop app & download engine (HLS/DASH/HTTP-FLV, segmented HTTP, BitTorrent, built-in player, Media Processing workbench, `aria2`/native JSON-RPC, protocol v3 plugin host) · 桌面主程序与下载/媒体处理引擎 | Rust · GPUI · MIT |
| [**`extension`**](https://github.com/solen-app/extension) | Official browser extension for Chrome, Edge, Firefox, and macOS Safari (MV3, download handoff, media sniffing, per-site authorized in-memory Cookie sharing) · 四大浏览器官方扩展 | JavaScript (MV3) · Python CI · MIT |
| [**`plugins`**](https://github.com/solen-app/plugins) | Official compliant plugin registry (`yt-dlp`, `Telegram`, `GitHub`, `Hugging Face`, `WebDAV / OpenList`, `Galleries & Podcasts`), `minisign`-signed dual indexes & local dev toolchain · 官方合规插件仓库与验签发布流水线 | Python · Protocol v3 · MIT |
| [**`site`**](https://github.com/solen-app/site) | Official website ([solenapp.org](https://solenapp.org)), trilingual docs, plugin directory, developer portal, release mirror & live update broadcast · 官方网站、三语文档与插件目录 | Astro · Cloudflare · MIT |
| [**`homebrew-tap`**](https://github.com/solen-app/homebrew-tap) | Official Homebrew Cask tap for macOS (`brew install --cask solen-app/tap/solen`) · macOS 官方 Homebrew Cask 源 | Ruby · MIT |
| [**`scoop-bucket`**](https://github.com/solen-app/scoop-bucket) | Official Scoop bucket for Windows (`scoop install solen/solen`) · Windows 官方 Scoop 软件源 | JSON · MIT |
