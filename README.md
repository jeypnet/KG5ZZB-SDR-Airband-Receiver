<div align="center">

# ✈ RAQIA SDR Airband Scanner

**Hear pilots and air traffic control, see the planes around you on a map and read the messages they send,**<br>
**with an inexpensive RTL-SDR USB dongle.** Everything from your own antenna, offline.

<br>

[![Download RAQIA SDR Airband Scanner for Windows](https://img.shields.io/badge/⬇_Download-Latest_version_·_Windows-0369A1?style=for-the-badge)](https://raqiasdr.com/download?os=windows)
[![macOS](https://img.shields.io/badge/⬇_macOS-Apple_silicon_·_Intel-333?style=for-the-badge&logo=apple)](https://raqiasdr.com/download)
[![Linux](https://img.shields.io/badge/⬇_Linux-64--bit-333?style=for-the-badge&logo=linux&logoColor=white)](https://raqiasdr.com/download)
<br><br>

<a href="https://raqiasdr.com/updates?from=github"><img src="docs/images/email-updates-signup.png" alt="Get new versions by email: sign up free" width="100%"></a>

[![Watch the video](https://img.shields.io/badge/▶_Watch_the_video_tour-0369A1?style=for-the-badge)](https://www.youtube.com/watch?v=goeztXP14rk) [![Support](https://img.shields.io/badge/💬_Report_a_problem-555?style=for-the-badge)](https://raqiasdr.com/support) [![Connect on LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/jeypnet/)
<br>
**Free download** · Windows · macOS · Linux · English · Español · 中文 · 日本語 · no install · [release notes](https://github.com/jeypnet/KG5ZZB-Radio-Apps/releases/tag/airband-v1.0.9)

**[Full guide, measurements and all downloads → KG5ZZB Radio Apps](https://github.com/jeypnet/KG5ZZB-Radio-Apps)**

</div>

[![RAQIA SDR Airband Scanner](docs/images/airband-v1-hero-free.png)](docs/images/airband-v1-hero-free.png)

| 🎧 **LISTEN** | ✈ **MAP** | ✉ **MESSAGES** |
|:---:|:---:|:---:|
| [![Listening](docs/images/listen.png)](docs/images/listen.png) | [![Planes on the map](docs/images/map.png)](docs/images/map.png) | [![Messages in plain words](docs/images/messages.png)](docs/images/messages.png) |
| A scanner for pilots and air traffic control, channels found for you | Every plane around you on an offline map | Plane messages explained in one simple sentence |

- 🎙 **CLEAR VOICE:** louder, crisper voices with less hiss, with one button.
- ⚡ **Our own RTL-SDR driver:** the scanner almost twice as fast as with the free driver. [See the measurements](https://github.com/jeypnet/KG5ZZB-Radio-Apps/blob/main/docs/airband-driver.md).
- 🔧 **One-click dongle setup** on Windows.
- 📻 **Two receivers, plug and play:** MAP + VOICE or MAP + MESSAGES, side by side.
- 🆕 **New in 1.0.9:** a much cleaner CLEAR VOICE (the hiss between words almost gone, voices stay natural), add your own frequencies, and HackRF One support (beta). [Release notes](https://github.com/jeypnet/KG5ZZB-Radio-Apps/releases/tag/airband-v1.0.9)

## ⬇ Downloads for every system

| System | Version | Download |
|---|---|---|
| 🪟 **Windows 10 / 11** (64-bit) | **1.0.9** · free | **[KG5ZZB-SDR-Airband-Receiver-1.0.9-windows-x64.zip](https://github.com/jeypnet/KG5ZZB-Radio-Apps/releases/download/airband-v1.0.9/KG5ZZB-SDR-Airband-Receiver-1.0.9-windows-x64.zip)** |
| 🍎 **macOS** 12+, Apple silicon (M1–M4) | **1.0.9** · free | **[KG5ZZB-SDR-Airband-Receiver-1.0.9-macos-arm64.zip](https://github.com/jeypnet/KG5ZZB-Radio-Apps/releases/download/airband-v1.0.9/KG5ZZB-SDR-Airband-Receiver-1.0.9-macos-arm64.zip)** |
| 🍎 **macOS** 12+, Intel | **1.0.9** · free | **[KG5ZZB-SDR-Airband-Receiver-1.0.9-macos-x64.zip](https://github.com/jeypnet/KG5ZZB-Radio-Apps/releases/download/airband-v1.0.9/KG5ZZB-SDR-Airband-Receiver-1.0.9-macos-x64.zip)** |
| 🐧 **Linux** 64-bit, with a desktop | **1.0.9** · free | **[KG5ZZB-SDR-Airband-Receiver-1.0.9-linux-x64.tar.gz](https://github.com/jeypnet/KG5ZZB-Radio-Apps/releases/download/airband-v1.0.9/KG5ZZB-SDR-Airband-Receiver-1.0.9-linux-x64.tar.gz)** |

- **Windows:** unzip the whole folder and run `RAQIA-SDR-Airband-Scanner.exe`. A brand-new dongle: press **🔧 Set up dongle** once. If Windows says "Windows protected your PC", click **More info → Run anyway**.
- **Mac:** move the app to Applications and open it. The app is signed and notarized by Apple; macOS asks once to confirm it was downloaded from the internet: click **Open**.
- **Linux:** copy the included udev rule once so your user can open the dongle; steps in `README-LINUX.txt` inside the archive.
- **🌐 Languages:** English, Español, 中文 and 日本語 (automatic, or the 🌐 button).
- **Free download.** The scanner and the plane map are free, for good. For the first 30 days every extra is switched on too; after that, CLEAR VOICE, HOLD, MONITOR, DELAY and plane messages are an optional upgrade inside the app.

All versions: [Releases](https://github.com/jeypnet/KG5ZZB-Radio-Apps/releases).

[![Get new versions by email: sign up free](docs/images/email-updates-signup.png)](https://raqiasdr.com/updates?from=github)

## 📻 Compatible receivers

| Receiver | Models | Notes |
|---|---|---|
| **RTL-SDR dongles** with an R820T, R820T2, R828D or R860 tuner | Nooelec NESDR SMArt v4 / v5, NESDR Mini 2+, NESDR Nano 2+ / 3 · RTL-SDR Blog V3 and V4 · other RTL2832U sticks with these tuners | Our own driver from 0.8.0. One-click USB setup on Windows. |
| **SDRplay** | RSP1, RSP1A, RSP1B, RSP2, RSP2pro, RSPduo (both tuners at once), RSPdx, RSPdx-R2 | **BETA**, from 0.7.0. Install the free SDRplay API from [sdrplay.com](https://www.sdrplay.com/api/) first (SDRuno users already have it). |
| **Airspy** | Airspy R2, Airspy Mini | **BETA**, from 0.7.0. |
| **HackRF** | HackRF One | **BETA**, from 1.0.9. Our own driver; one-click USB setup on Windows. |
| Not supported | Very old RTL-SDR sticks with an E4000, FC0012, FC0013 or FC2580 tuner (for example the NESDR XTR) | |

**Antennas:** a simple dipole or whip for the airband (118–137 MHz) and a 1090 MHz antenna for planes. With two receivers, give each one its own antenna; the app finds which is which.

## 📬 Stay in the loop
New versions and new RAQIA radio apps go out by email first.

[![Get new versions by email: sign up free](docs/images/email-updates-signup.png)](https://raqiasdr.com/updates?from=github)

Older version 0.6.2 stays available here under [Releases](../../releases) for old links.

All rights reserved © 2026 RAQIA ([LICENSE](LICENSE)). Third-party components: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Support the project on [Ko-fi](https://ko-fi.com/kg5zzb).
