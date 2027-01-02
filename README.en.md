<div align="center">
  <img src="assets/logo.svg" width="88" height="88" alt="ZhangQiong Logo" />
  <h1>ZhangQiong (MU5250) · 掌穹</h1>
  <p><strong>Modern Touch UI, Web Dashboard &amp; One-Click Installer for ZTE U60 Pro (MU5250)</strong></p>

  <p>
    <strong><a href="https://m.tb.cn/h.Qb4RhBZ?tk=riQt6tUPbfj">Buy an activation code on Xianyu (闲鱼)</a></strong><br />
    New Year’s Day offer · CNY 29.99 for long-term updates and future access to the source code.
  </p>

  <p>
    <a href="https://u60.umdsgs.com">🌐 Official Site &amp; Live Demo</a> ·
    <a href="docs/guide.en.md">📖 User Guide &amp; Icons</a> ·
    <a href="docs/showcase.en.md">🖼️ Interface Gallery</a> ·
    <a href="https://github.com/lele2580/zhangqiong-MU5250/releases">📦 Releases</a> ·
    <a href="CHANGELOG.md">📝 Changelog</a> ·
    <a href="https://github.com/lele2580/zhangqiong-MU5250/issues">💬 Issues</a>
  </p>

  <p>
    <a href="README.md">简体中文 / Bilingual</a> | <strong>English</strong>
  </p>
</div>

---

> **Note**: This repository hosts official documentation, release notes, issue tracking, and signed installer downloads for ZhangQiong. Source code is currently closed; please download binaries exclusively from [u60.umdsgs.com](https://u60.umdsgs.com) or [GitHub Releases](https://github.com/lele2580/zhangqiong-MU5250/releases).

## 30-second walkthrough (0.4.3.6)

The 0.4.3.6 video shows brightness controls, Wi-Fi sharing, guest Wi-Fi, connected devices, and the speed ring. The 0.4.3.7 gallery below shows the current diagnostics. The video has Mandarin narration and Simplified Chinese subtitles.

[![ZhangQiong walkthrough cover. Open the landscape video.](assets/demo/cover.jpg)](assets/demo/zhangqiong-demo-landscape.mp4)

[Download landscape video · 16∶9](assets/demo/zhangqiong-demo-landscape.mp4?raw=true) · [Download portrait video · 9∶16](assets/demo/zhangqiong-demo-portrait.mp4?raw=true)

## Interface gallery

| Touch screen | Web dashboard |
| --- | --- |
| [![Home screen, DNS repair notice, and Control Center](assets/showcase/screen-home.jpg)](docs/showcase.en.md#device-touchscreen) | [![Desktop and mobile dashboard](assets/showcase/web-overview.jpg)](docs/showcase.en.md#desktop-and-mobile-web-panels) |
| **Diagnostics** | **Installer** |
| [![Diagnostics, four-layer check, and Smart DNS](assets/showcase/screen-network.jpg)](docs/showcase.en.md#connection-diagnostics) | [![Installer device checks and installation options](assets/showcase/installer-check.jpg)](docs/showcase.en.md#macos-and-windows-installer) |

[📖 User Guide &amp; System Icon Reference](docs/guide.en.md) · [🖼️ More screenshots (themes, battery care, maintenance, plugins)](docs/showcase.en.md)

## Highlights

- **Interactive Live Demo**: Preview the touch screen and responsive web panels directly at [https://u60.umdsgs.com](https://u60.umdsgs.com).
- **Brand-New Stock U60 Pro Support**: Built-in official ADB binaries and two-stage USB debugging unlock (supporting both earlier direct-enable firmware and newer B31 encrypted backup/restore firmware) with automatic local stock backup preservation.
- **Non-Destructive A/B Slot In-Place Install**: Never flashes read-only partitions. Automatically backs up and disables silent vendor OTA updates, deploys an Ed25519-only Wi-Fi Rescue SSH channel (`:2222`), and begins with a 10-minute safe trial before persisting.
- **Offline Package + Cloud Update Checker & Lossless Upgrade**: Ships with a signed offline package, automatically checks for newer signed cloud versions, and upgrades existing devices losslessly with a 60-second health check and automatic rollback on failure.
- **Rich Router Experience**: 4 glassmorphic themes with translucency tuning, 5G/4G band locking, carrier & RSRP/RSRQ/SINR telemetry, four-layer network checks, automatic DNS failover, read-only network event timelines, low-latency QoS, 40–60% battery bypass care, SMS OTP copy & optional forwarding, and monthly data ledger.

## Downloads

Get the latest installer from **[GitHub Releases](https://github.com/lele2580/zhangqiong-MU5250/releases)**:

- **macOS (Apple Silicon & Intel Universal)**: `zhangqiong-0.4.3.7-mac.zip`
- **Windows (x64)**: `zhangqiong-0.4.3.7-windows.zip`
- **Integrity Checksums**: `SHA256SUMS`

### Verify Checksums

```bash
# macOS / Linux
shasum -a 256 -c SHA256SUMS

# Windows (PowerShell)
Get-FileHash .\zhangqiong-0.4.3.7-windows.zip -Algorithm SHA256
```

### First-Run OS Prompts
- **macOS**: As an independent release without paid Apple notarization, open **System Settings → Privacy & Security → Open Anyway** (or right-click `掌穹安装器.app` → **Open**) on first launch.
- **Windows**: Click **More info → Run anyway** if Microsoft Defender SmartScreen prompts.

## Trial, Privacy & Legal

- **7-Day Free Trial**: Full features unlocked upon first online connection. After expiration, internet, Wi-Fi, SMS, battery care, data ledger, installed plugins, and security updates continue working normally. Activation unlocks feature updates and plugin updates (one license per device, non-transferable).
- [Buy an activation code on Xianyu (闲鱼)](https://m.tb.cn/h.Qb4RhBZ?tk=riQt6tUPbfj). New Year’s Day offer · CNY 29.99 for long-term updates and future access to the source code.
- **Privacy**: Only a one-way hashed device identifier and software version are transmitted for trial/activation. IMEI, phone numbers, and SMS messages are never collected.
- **Third-Party Licenses**: See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
- **Disclaimer**: Independent personal project; not affiliated with ZTE Corporation.
