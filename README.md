# TikRust

Lightweight native Windows broadcast client built in Rust (`egui` + Direct3D 11) that runs on top of your locally installed **TikTok LIVE Studio** runtime without launching the full official Electron interface.

> **Current Version:** `v0.8.62` (Early Beta, WIP)  
> **Note:** This public repository hosts official release builds, documentation, and issue tracking only. Source code is not published here.

## Before You Use

1. **Early beta (`v0.8.62`).**  
   TikRust is still under active development. Many features are unfinished, and there are still known and unknown bugs. Expect occasional crashes, UI glitches, or missing controls compared to the official TikTok LIVE Studio.
2. **Unofficial third-party client.**  
   TikRust is an independent third-party frontend that uses the local **TikTok LIVE Studio** MediaSDK runtime already installed on your PC. It is not affiliated with, endorsed by, or supported by TikTok or ByteDance. Updates to TikTok LIVE Studio or platform APIs may break TikRust without warning, and using unofficial clients may carry account restriction or policy risks. Use at your own discretion and risk.

## Download

| Platform | Download |
| --- | --- |
| Windows 10/11 (64-bit) | [TikRust-Studio-v0.8.62-win64.zip](https://github.com/sergioregar/TikRust/releases/download/v0.8.62/TikRust-Studio-v0.8.62-win64.zip) |
| Linux | Coming soon |

Check the [Releases](https://github.com/sergioregar/TikRust/releases) page for release notes, SHA-256 checksums, and older versions.

### Quick Start

1. Make sure official **TikTok LIVE Studio** is installed on your PC.
2. Download and extract [TikRust-Studio-v0.8.62-win64.zip](https://github.com/sergioregar/TikRust/releases/download/v0.8.62/TikRust-Studio-v0.8.62-win64.zip).
3. Run **`TikRust Studio.exe`**.

## Highlights

- **Native Rust UI (`egui` + Direct3D 11):** Lower memory and CPU overhead than the official Electron/Chromium interface.
- **Dual Canvas (`16:9` + `9:16`):** Landscape and portrait scene composition with real-time preview.
- **Scene & Source Support:** Display, Game, Window, Camera, Capture Card, Browser, Image, Media, Text, Mobile Cast, and more.
- **Audio Mixer & Broadcast Tools:** Built-in Audio Mixer, real-time Live Chat (with detached chat window), Live Monitor metrics, OBS Virtual Camera, Web Remote, and built-in update checker.

## Requirements

- **OS:** Windows 10 / 11 64-bit (`x86_64`) with a Direct3D 11 compatible GPU
- **TikTok LIVE Studio:** Installed locally on the same PC (TikRust stages the required runtime components from your local installation and does not redistribute TikTok proprietary binaries)
- **Account:** A TikTok account with approved [TikTok LIVE PC access](https://tiktok.com/falcon/live_g/live_access_pc_apply/result/index.html?id=GL6399433079641606942&lang=en-US)

## Feedback, Bug Reports & Community

Since `v0.8.62` is still an early beta, bug reports and feature suggestions are welcome via:

- **GitHub Issues:** [github.com/sergioregar/TikRust/issues](https://github.com/sergioregar/TikRust/issues)
- **Discord:** [discord.gg/e2adn4Gb2](https://discord.gg/e2adn4Gb2)
  - `#report`: report bugs and issues
  - `#req-feature`: request new features or improvements
  - `#beta-release`: follow beta release updates

When reporting a bug, please include:
- TikRust version
- Installed TikTok LIVE Studio version
- Windows version and GPU model
- Steps to reproduce the issue

## Disclaimer

TikRust is an unofficial, independent third-party project. "TikTok" and "TikTok LIVE Studio" are trademarks of ByteDance Ltd. This software is provided "as is", without warranty of any kind. You assume all risks associated with using an unofficial third-party client with your TikTok account.