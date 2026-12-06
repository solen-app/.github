<p align="center">
  <img src="https://raw.githubusercontent.com/solen-app/.github/main/profile/assets/banner.svg" width="100%" alt="Solen — Video-first native desktop downloader">
</p>

**Solen** is a native cross-platform desktop downloader built in Rust and rendered directly on the GPU with GPUI — no Electron, no web wrapper. Paste any stream, web page, file URL, cURL command, or magnet link into a single entry point to probe qualities, record live broadcasts, sniff streams, and resume downloads reliably across macOS, Windows, and Linux.

**Solen** 是用 Rust 与 GPUI 原生绘制的跨平台桌面下载器：从单一入口贴入流媒体、网页、普通文件、cURL 命令或磁力链接，自动完成画质探测、点播下载、直播录制、内置网页抓流与断点续传。

### Repositories · 仓库结构

| Repository | Role | Stack & License |
|---|---|---|
| [**`solen`**](https://github.com/solen-app/solen) | Native desktop & headless download engine (HLS, HTTP segmented, BitTorrent, JSON-RPC control, sandboxed plugin host) · 桌面与无头核心应用 | Rust · GPUI · MIT |
| [**`plugins`**](https://github.com/solen-app/plugins) | Official compliant plugin registry & automated verification CI · 官方合规插件仓库与自动校验流水线 | Python · JSON-RPC · MIT |
