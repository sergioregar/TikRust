# TikRust

Lightweight native Windows broadcast client built in Rust (`egui` + Direct3D 11) that runs on top of your locally installed **TikTok LIVE Studio** runtime without launching the full official Electron interface.

> **Current Version:** `v0.6.0` *(Early Beta — Work in Progress)*  
> **Distribution Status:** Public builds have not been uploaded yet. Check [Releases](https://github.com/sergioregar/TikRust/releases) once distribution begins.

## Before You Use

1. **Early development (`v0.6.0`) — incomplete features & bugs.**  
   TikRust is still under active development. Many features are unfinished or unpolished, and there are still numerous known and unknown bugs. Expect occasional crashes, UI glitches, or missing controls compared to the official TikTok LIVE Studio.
2. **Unofficial third-party client — use at your own risk.**  
   TikRust is an independent third-party frontend that hooks into and stages the local **TikTok LIVE Studio** MediaSDK runtime already installed on your PC. It is **not affiliated with, endorsed by, or supported by TikTok or ByteDance**. Because it relies on unofficial integration with TikTok LIVE Studio internals:
   - Updates to TikTok LIVE Studio or TikTok platform APIs may break TikRust without warning.
   - Using unofficial third-party broadcast clients may carry **account restriction or policy risks**. Use strictly at your own discretion and responsibility.

## Editions

| Edition | Canvas | Highlights |
| --- | --- | --- |
| **TikRust Studio** | Dual Canvas (`16:9` + `9:16`) | Full scene compositor (Display, Game, Window, Camera, Capture Card, Browser, Image, Media, Text, Mobile Cast), Audio Mixer, real-time Live Chat & detached chat window, Live Monitor metrics, OBS Virtual Camera, and Web Remote. |
| **TikRust Lite** | Single Canvas (`16:9` or `9:16`) | Streamlined, lighter build with the 5 core sources (Display, Game, Window, Image, Text) for lower RAM/GPU overhead. |

## Download

*Distribution packages for `v0.6.0` are currently being prepared and are not published yet.*

Once released, official Windows builds will be published exclusively on the [GitHub Releases](https://github.com/sergioregar/TikRust/releases) page of this repository.

## Requirements

- **OS:** Windows 10 / 11 64-bit (`x86_64`) with Direct3D 11 compatible GPU
- **TikTok LIVE Studio:** Must be installed locally on the same PC *(TikRust stages the required runtime components from your local installation and does not redistribute TikTok proprietary binaries)*
- **Account:** A TikTok account with approved [TikTok LIVE PC access](https://tiktok.com/falcon/live_g/live_access_pc_apply/result/index.html?id=GL6399433079641606942&lang=en-US)

## Feedback & Bug Reports

Because `v0.6.0` is still an early beta with many rough edges, bug reports and feedback are welcome through [GitHub Issues](https://github.com/sergioregar/TikRust/issues) once builds are available. When reporting a bug, please include:
- Edition (**TikRust Studio** or **TikRust Lite**) and app version
- Installed TikTok LIVE Studio version
- Windows version and GPU model
- Steps to reproduce the issue

## Disclaimer

TikRust is an unofficial, independent third-party project. "TikTok" and "TikTok LIVE Studio" are trademarks of ByteDance Ltd. This software is provided "as is", without warranty of any kind. You assume all risks associated with using an unofficial third-party client with your TikTok account.