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
    <a href="docs/showcase.md">🖼️ Interface Gallery</a> ·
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

## 30-second walkthrough

See brightness controls, connection diagnostics, QR-code Wi-Fi sharing, guest Wi-Fi, connected devices, and the live speed ring. The video has Mandarin narration and Simplified Chinese subtitles.

[![ZhangQiong walkthrough cover. Open the landscape video.](assets/demo/cover.jpg)](assets/demo/zhangqiong-demo-landscape.mp4)

[Download landscape video · 16∶9](assets/demo/zhangqiong-demo-landscape.mp4?raw=true) · [Download portrait video · 9∶16](assets/demo/zhangqiong-demo-portrait.mp4?raw=true)

## Interface gallery

| Touch screen | Web dashboard |
| --- | --- |
| [![Home screen, Control Center, and lock screen](assets/showcase/screen-home.jpg)](docs/showcase.md#机身触控小屏) | [![Desktop and mobile dashboard](assets/showcase/web-overview.jpg)](docs/showcase.md#电脑和手机网页面板) |
| **Diagnostics** | **Installer** |
| [![Connection diagnostics, QR sharing, and guest Wi-Fi](assets/showcase/screen-network.jpg)](docs/showcase.md#联网与排障) | [![Installer device checks and installation options](assets/showcase/installer-check.jpg)](docs/showcase.md#macos-和-windows-安装器) |

[📖 User Guide &amp; System Icon Reference](docs/guide.en.md) · [🖼️ More screenshots (themes, battery care, maintenance, plugins)](docs/showcase.md)

## Highlights

- **Interactive Live Demo**: Preview the touch screen and responsive web panels directly at [https://u60.umdsgs.com](https://u60.umdsgs.com).
- **Brand-New Stock U60 Pro Support**: Built-in official ADB binaries and two-stage USB debugging unlock (supporting both earlier direct-enable firmware and newer B31 encrypted backup/restore firmware) with automatic local stock backup preservation.
- **Non-Destructive A/B Slot In-Place Install**: Never flashes read-only partitions. Automatically backs up and disables silent vendor OTA updates, deploys an Ed25519-only Wi-Fi Rescue SSH channel (`:2222`), and begins with a 10-minute safe trial before persisting.
- **Offline Package + Cloud Update Checker & Lossless Upgrade**: Ships with a signed offline package, automatically checks for newer signed cloud versions, and upgrades existing devices losslessly with a 60-second health check and automatic rollback on failure.
- **Rich Router Experience**: 4 glassmorphic themes with translucency tuning, 5G/4G band locking, carrier & RSRP/RSRQ/SINR telemetry, connection diagnostics, low-latency QoS, 40–60% battery bypass care, SMS OTP copy & optional forwarding, and monthly data ledger.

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
