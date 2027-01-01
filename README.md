# TikRust

**100% Free**, lightweight native Windows & Linux broadcast studio built in Rust (`egui` + Direct3D 11 / OpenGL) for TikTok LIVE.

> [!IMPORTANT]
> **TikRust is 100% FREE.**
> There are no paid versions, license keys, paywalls, or subscriptions. Official builds are **only** distributed for free on this GitHub repository ([github.com/sergioregar/TikRust](https://github.com/sergioregar/TikRust)). If anyone is selling TikRust or charging for access, it is unofficial — do not pay for it.

> **Current Version:** `v0.8.80` (Early Beta, WIP)  
> **Note:** This public repository hosts official free release builds, documentation, third-party license notices, and issue tracking only. Source code is not published here.

## Before You Use

1. **100% Free Software.**  
   TikRust is completely free for everyone to download and use. Always verify downloads from this official Releases page and check the SHA-256 checksum.
2. **Early beta (`v0.8.80`).**  
   TikRust is still under active development. Many features are unfinished, and there are still known and unknown bugs. Expect occasional crashes, UI glitches, or missing controls compared to the official TikTok LIVE Studio.
3. **Unofficial third-party client.**  
   TikRust is an independent third-party client. It is not affiliated with, endorsed by, or supported by TikTok or ByteDance. Updates to TikTok LIVE Studio or platform APIs may break TikRust without warning, and using unofficial clients may carry account restriction or policy risks. Use at your own discretion and risk.

## Download (100% Free)

| Platform | Download |
| --- | --- |
| Windows 10/11 (64-bit) | [TikRust-Studio-v0.8.80-win64.zip](https://github.com/sergioregar/TikRust/releases/download/v0.8.80/TikRust-Studio-v0.8.80-win64.zip) |
| Linux (x86_64 AppImage) | [TikRust-Studio-v0.8.80-x86_64.AppImage](https://github.com/sergioregar/TikRust/releases/download/v0.8.80/TikRust-Studio-v0.8.80-x86_64.AppImage) |

Check the [Releases](https://github.com/sergioregar/TikRust/releases) page for release notes, SHA-256 checksums, and older versions.

### Quick Start

**Windows**
1. Download and extract [TikRust-Studio-v0.8.80-win64.zip](https://github.com/sergioregar/TikRust/releases/download/v0.8.80/TikRust-Studio-v0.8.80-win64.zip).
2. Run **`TikRust Studio.exe`**.
3. *(Optional)* If you use **TikTok MediaSDK** engine mode (default, supports Android/iOS Mobile Cast), make sure official **TikTok LIVE Studio** is installed locally on your PC. You can also switch to **TikRust Engine (Standalone)** under **Settings -> System**.

**Linux (AppImage)**
1. Download [TikRust-Studio-v0.8.80-x86_64.AppImage](https://github.com/sergioregar/TikRust/releases/download/v0.8.80/TikRust-Studio-v0.8.80-x86_64.AppImage).
2. Make it executable and run it:
   ```bash
   chmod +x TikRust-Studio-v0.8.80-x86_64.AppImage
   ./TikRust-Studio-v0.8.80-x86_64.AppImage
   ```

## Highlights

- **100% Free:** No license fees, no subscriptions, and no locked features.
- **Native Rust UI (`egui` + Direct3D 11 / OpenGL):** Lower memory and CPU overhead than the official Electron/Chromium interface, with both LIVE Studio style and OBS style layouts.
- **Dual Canvas (`16:9` + `9:16`):** Landscape and portrait scene composition with real-time preview, scene transitions, and per-scene hotkeys.
- **Scene & Source Support:** Display, Game, Window, Camera, Capture Card, Browser, Image, Media, Text, Mobile Cast, Advanced Filters (including Blur, Color Correction, Chroma Key, LUT, Sharpen), and more.
- **Audio Mixer & Broadcast Tools:** Built-in Audio Mixer (with RNNoise noise suppression and mic filters), YouTube Music & Spotify Music Player (Spotify on Windows), real-time Live Chat (with detached click-through window), Live Monitor metrics, OBS Virtual Camera, Web Remote, and one-click updater.

## Requirements

- **OS:** Windows 10 / 11 64-bit (`x86_64`) with a Direct3D 11 compatible GPU, or Linux 64-bit (`x86_64` AppImage)
- **TikTok LIVE Studio:** Required only on Windows if using the **TikTok MediaSDK** engine mode (TikRust stages the required runtime components from your local installation and does not redistribute TikTok proprietary binaries)
- **Account:** A TikTok account with approved [TikTok LIVE PC access](https://tiktok.com/falcon/live_g/live_access_pc_apply/result/index.html?id=GL6399433079641606942&lang=en-US)

## Credits & Third-Party Licenses

TikRust Studio gratefully uses and builds upon the work of these open-source projects and creators:

- **Microphone noise suppression:** [nnnoiseless](https://github.com/jneem/nnnoiseless) / RNNoise (Xiph.Org) — `BSD-3-Clause`
- **Song playback:** [Symphonia](https://github.com/pdeljanov/Symphonia) (The Project Symphonia Developers) — `MPL-2.0`
- **Parts of the Spotify client (Windows):** [Rustify](https://github.com/Davidonchik/rustify) by **Davidonchik** — `MIT`
- **Audio key component of the Spotify player (Windows):** [SpotiRip-Lossless](https://github.com/mcbabel/SpotiRip-Lossless) by **mcbabel**, adapted for TikRust (ported to Rust for real-time playback) — [`CC BY-NC-SA 4.0`](https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode) *(non-commercial)*
- **Interface font:** [TikTok Sans](https://github.com/tiktok/TikTokSans) (TikTok Inc.) — `SIL OFL 1.1`
- **Balinese text:** [Noto Sans Balinese](https://github.com/notofonts/balinese) (The Noto Project Authors) — `SIL OFL 1.1`
- **Music Player inspiration:** Originally inspired by [grapedjuice/aeri](https://github.com/grapedjuice/aeri)

Full third-party license texts are available in [THIRD_PARTY_LICENSES.txt](./THIRD_PARTY_LICENSES.txt).

## Feedback, Bug Reports & Community

Since `v0.8.80` is still an early beta, bug reports and feature suggestions are welcome via:

- **GitHub Issues:** [github.com/sergioregar/TikRust/issues](https://github.com/sergioregar/TikRust/issues)
- **Discord:** [discord.gg/e2adn4Gb2](https://discord.gg/e2adn4Gb2)
  - `#report`: report bugs and issues
  - `#req-feature`: request new features or improvements
  - `#beta-release`: follow beta release updates

When reporting a bug, please include:
- TikRust version and OS (Windows / Linux)
- Installed TikTok LIVE Studio version (if using MediaSDK on Windows)
- GPU model
- Steps to reproduce the issue

## Disclaimer

TikRust is a 100% free, unofficial, independent third-party project. "TikTok" and "TikTok LIVE Studio" are trademarks of ByteDance Ltd. This software is provided "as is", without warranty of any kind. You assume all risks associated with using an unofficial third-party client with your TikTok account.
