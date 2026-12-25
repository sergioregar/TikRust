# TikRust

Lightweight native Windows broadcast client built in Rust (`egui` + Direct3D 11) that runs on top of your locally installed **TikTok LIVE Studio** runtime without launching the full official Electron interface.

> **Current Version:** `v0.7.0` *(Early Beta — Work in Progress)*  
> **Closed-Source Distribution:** This public repository hosts official release builds, documentation, and issue tracking only (no source code).

## Before You Use

1. **Early development (`v0.7.0`) — incomplete features & bugs.**  
   TikRust is still under active development. Many features are unfinished or unpolished, and there are still numerous known and unknown bugs. Expect occasional crashes, UI glitches, or missing controls compared to the official TikTok LIVE Studio.
2. **Unofficial third-party client — use at your own risk.**  
   TikRust is an independent third-party frontend that hooks into and stages the local **TikTok LIVE Studio** MediaSDK runtime already installed on your PC. It is **not affiliated with, endorsed by, or supported by TikTok or ByteDance**. Because it relies on unofficial integration with TikTok LIVE Studio internals:
   - Updates to TikTok LIVE Studio or TikTok platform APIs may break TikRust without warning.
   - Using unofficial third-party broadcast clients may carry **account restriction or policy risks**. Use strictly at your own discretion and responsibility.

## Download

| Platform | Version | Package |
| --- | --- | --- |
| Windows 10/11 (64-bit) | `v0.7.0` | [TikRust-Studio-v0.7.0-win64.zip](https://github.com/sergioregar/TikRust/releases/download/v0.7.0/TikRust-Studio-v0.7.0-win64.zip) |

See the [Releases](https://github.com/sergioregar/TikRust/releases) page for release notes, SHA-256 checksums, and previous versions.

### Quick Start

1. Make sure official **TikTok LIVE Studio** is installed on your PC.
2. Download and extract [TikRust-Studio-v0.7.0-win64.zip](https://github.com/sergioregar/TikRust/releases/download/v0.7.0/TikRust-Studio-v0.7.0-win64.zip).
3. Run **`TikRust Studio.exe`**.

## Highlights

- **Native Rust UI (`egui` + Direct3D 11):** Lower memory and CPU overhead than the official Electron/Chromium interface.
- **Dual Canvas (`16:9` + `9:16`):** Landscape and portrait scene composition with real-time preview.
- **Scene & Source Support:** Display, Game, Window, Camera, Capture Card, Browser, Image, Media, Text, Mobile Cast, and more.
- **Audio Mixer & Broadcast Tools:** Built-in Audio Mixer, real-time Live Chat (with detached chat window), Live Monitor metrics, OBS Virtual Camera, Web Remote, and built-in update checker.

## Requirements

- **OS:** Windows 10 / 11 64-bit (`x86_64`) with Direct3D 11 compatible GPU
- **TikTok LIVE Studio:** Must be installed locally on the same PC *(TikRust stages the required runtime components from your local installation and does not redistribute TikTok proprietary binaries)*
- **Account:** A TikTok account with approved [TikTok LIVE PC access](https://tiktok.com/falcon/live_g/live_access_pc_apply/result/index.html?id=GL6399433079641606942&lang=en-US)

## Feedback, Bug Reports & Community

Because `v0.7.0` is still an early beta with many rough edges, bug reports and feature suggestions are very welcome via:

- **GitHub Issues:** [github.com/sergioregar/TikRust/issues](https://github.com/sergioregar/TikRust/issues)
- **Discord Community:** [discord.gg/e2adn4Gb2](https://discord.gg/e2adn4Gb2)
  - `#report` — report bugs and issues
  - `#req-feature` — request new features or improvements
  - `#beta-release` — follow beta release updates

When reporting a bug, please include:
- TikRust version
- Installed TikTok LIVE Studio version
- Windows version and GPU model
- Steps to reproduce the issue

## Disclaimer

TikRust is an unofficial, independent third-party project. "TikTok" and "TikTok LIVE Studio" are trademarks of ByteDance Ltd. This software is provided "as is", without warranty of any kind. You assume all risks associated with using an unofficial third-party client with your TikTok account.