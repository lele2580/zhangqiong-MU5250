<div align="center">
  <img src="assets/logo.svg" width="88" height="88" alt="ZhangQiong Logo" />
  <h1>掌穹 · ZhangQiong (MU5250)</h1>
  <p><strong>中兴 U60 Pro（MU5250）新一代触控小屏、网页面板与全套一键安装器</strong></p>
  <p><strong>Modern Touch UI, Web Dashboard &amp; One-Click Installer for ZTE U60 Pro (MU5250)</strong></p>

  <p>
    <strong><a href="https://m.tb.cn/h.Qb4RhBZ?tk=riQt6tUPbfj">购买激活码</a>（闲鱼）</strong><br />
    元旦特惠 29.99 享长期更新以及后续源码共享
  </p>

  <p>
    <a href="https://u60.umdsgs.com">🌐 官网与在线样机 / Live Demo</a> ·
    <a href="docs/guide.md">📖 使用说明与图标图鉴 / Guide</a> ·
    <a href="docs/showcase.md">🖼️ 界面图集 / Gallery</a> ·
    <a href="https://github.com/lele2580/zhangqiong-MU5250/releases">📦 下载安装器 / Downloads</a> ·
    <a href="CHANGELOG.md">📝 更新日志 / Changelog</a> ·
    <a href="https://github.com/lele2580/zhangqiong-MU5250/issues">💬 反馈与建议 / Issues</a>
  </p>

  <p>
    <strong>简体中文</strong> | <a href="#english">English</a> (<a href="README.en.md">Standalone English README</a>)
  </p>
</div>

---

> **说明 / Note**：本仓库用于发布掌穹的官方文档、版本更新日志、问题反馈与官方安装器发行包（Releases）。掌穹核心源码暂未公开，所有安装包均经过数字签名校验，请仅从 [官网](https://u60.umdsgs.com) 或本仓库 [Releases](https://github.com/lele2580/zhangqiong-MU5250/releases) 获取。

---

## 简体中文

### 这是什么？

**掌穹（ZhangQiong）** 是专为中兴 **U60 Pro（MU5250）** 打造的独立触控小屏与网页面板套件，并配套提供面向 **全新原厂设备** 与 **已装老版本设备** 的 macOS / Windows 图形化一键安装器。

- **在线互动样机**：无需安装，直接访问 [https://u60.umdsgs.com](https://u60.umdsgs.com) 即可在浏览器中点按体验小屏与网页界面。
- **开箱即用**：安装器内置官方跨平台 ADB 工具与已签名的离线刷机包，全新原厂 U60 Pro 插线即可按向导完成开启调试、设备体检、安全试用与一键安装。

### 30 秒上手演示（0.4.3.6）

跟着中文旁白查看机身小屏和网页面板的日常操作，包括下拉调亮度、扫码联网、访客网络和圆环网速显示。新版稳网诊断请看下方 0.4.3.7 图集和互动样机。

[![掌穹小屏样机封面，点击打开 0.4.3.6 横版视频](assets/demo/cover.jpg)](assets/demo/zhangqiong-demo-landscape.mp4)

[下载横版 · 16∶9](assets/demo/zhangqiong-demo-landscape.mp4?raw=true) · [下载竖版 · 9∶16](assets/demo/zhangqiong-demo-portrait.mp4?raw=true)

### 界面展示与使用说明

[📖 功能介绍、系统图标图鉴与使用说明](docs/guide.md) · [🖼️ 查看完整界面图集](docs/showcase.md) · [🌐 官网指南页](https://u60.umdsgs.com/guide.html)

| 机身小屏 | 网页面板 |
| --- | --- |
| [![小屏首页、DNS 修复提示和控制中心](assets/showcase/screen-home.jpg)](docs/showcase.md#机身触控小屏) | [![电脑和手机网页面板](assets/showcase/web-overview.jpg)](docs/showcase.md#电脑和手机网页面板) |
| **联网诊断** | **电脑安装器** |
| [![稳网诊断、四层体检和 DNS 容灾](assets/showcase/screen-network.jpg)](docs/showcase.md#联网与排障) | [![安装器设备体检和安装选项](assets/showcase/installer-check.jpg)](docs/showcase.md#macos-和-windows-安装器) |

### 核心特性

#### 1. 统一的触控小屏与网页面板
- **四套高质感主题与通透度调节**：小屏与 `192.168.0.1` 电脑/手机网页面板视觉统一、实时联动切换，配套定制开机动画与关机充电画面。
- **蜂窝与网络控制**：5G/4G 频段锁定、NR/LTE 载波与信号参数（RSRP/RSRQ/SINR）实时监控、智能稳网、四层网络体检、DNS 自动容灾、只读事件时间线和三档网络优化。
- **供电与电池养护**：40–60% 电池养护直供模式、充电宝反向供电切换、USB 模式与温度状态监控。
- **短信与流量账本**：验证码一键复制、短信转发（支持 Telegram / Bark / 企业微信 / 飞书等，默认关闭）、月度流量限额与定日清零。

#### 2. 安全、可逆的全新原厂机一键安装器（v2.0）
- **支持全新原厂 U60 Pro（MU5250）**：自动兼容较早固件免重启直开 USB 调试，以及较新固件的原厂加密配置备份 → 本地离线校验注入 → 用户二次确认 → 恢复重启全流程，并自动在电脑本地留存未改动的原始原厂配置备份供随时下载。
- **A/B 槽原地安全安装，不刷写只读分区**：不改动系统只读闪存分区，默认备份并关闭中兴原厂后台自动升级（防止被静默升级覆盖回原厂），卸载时完整还原。
- **10 分钟安全试用与异常自动回退**：首次安装先进入 10 分钟试用期（不改开机文件，断电或重启即回原厂），确认无误后再固化；运行期连续异常会自动回退上一版或原厂系统。
- **内置独立救援通道（Wi-Fi SSH :2222）**：仅使用本机自动生成的 Ed25519 密钥与主机指纹校验，拔线或遇到异常时无需数据线即可远程维护或退回原厂。
- **内置离线刷机包 + 云端查新与一键无损升级**：无网可直接使用内置签名包完成安装或升级；联网后自动静默检查云端新版，支持高速下载校验缓存并一键无损升级（完整保留激活状态、配置、主题与插件数据，异常自动回退）。
- **冲突检测与脱敏诊断**：自动识别第三方残留自启或端口冲突（可点击查看详情并一键备份隔离），支持一键导出自动剔除 IMEI/密码/密钥等隐私字段的脱敏诊断包。

### 下载与安装

前往 **[Releases 页面](https://github.com/lele2580/zhangqiong-MU5250/releases)** 或 **[掌穹官网](https://u60.umdsgs.com)** 下载对应平台的最新版本：

| 平台 | 文件名 | 说明 |
| --- | --- | --- |
| **macOS**（Apple Silicon & Intel 通用） | `zhangqiong-0.4.3.8-mac.zip` | 解压后双击 `掌穹安装器.app` |
| **Windows**（64 位 x64） | `zhangqiong-0.4.3.8-windows.zip` | 解压后双击 `掌穹安装器.exe` |
| **校验文件** | `SHA256SUMS` | 下载后核对文件 SHA-256 哈希值 |

#### 快速上手步骤
1. 用 USB-C 数据线将 U60 Pro 连接到电脑。
2. 解压下载的压缩包并打开 **掌穹安装器**（会在默认浏览器自动打开本机向导页面）。
   - **macOS 首次运行提示**：由于个人独立项目暂未配置 Apple 付费开发者公证，首次打开若系统提示无法验证开发者，请在「系统设置 → 隐私与安全性」底部点击「仍要打开」（或在访达中右键点击应用选择「打开」）。
   - **Windows 首次运行提示**：若 SmartScreen 弹出提示，点击「更多信息 → 仍要运行」。
3. 按向导完成操作：
   - **全新原厂机**：输入原厂管理后台密码一键开启 USB 调试 → 设备体检通过 → 一键原地安全安装 → 10 分钟安全试用 → 确认固化。
   - **已安装旧版掌穹**：打开安装器后直接点击「一键无损升级」即可，所有设置与激活状态自动保留。

### 试用与授权说明

- **免费试用 7 天**：设备首次联网后开始计算，试用期内所有功能全部开放。
- **试用到期后仍可永久正常使用**：上网、Wi-Fi、短信、供电养护、温控、流量账本、已安装插件以及安全更新均不受影响。
- **激活后解锁**：后续功能更新与插件在线更新（一个激活码仅绑定一台设备，不支持换绑）。
- [购买激活码](https://m.tb.cn/h.Qb4RhBZ?tk=riQt6tUPbfj)（闲鱼） · 元旦特惠 29.99 享长期更新以及后续源码共享

### 隐私与安全承诺

- 试用与激活仅上报由芯片序列号单向换算的设备标识与版本号（及激活码），**绝不上传 IMEI、手机号、短信内容或上网记录**。
- 短信转发功能默认关闭，开启后仅直接发往用户自己填写的 Webhook / 机器人地址。
- 第三方开源组件许可信息见 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)。

### 免责声明

掌穹为个人开发的独立第三方项目，与中兴通讯（ZTE Corporation）无任何官方关联。尽管安装器已设计多重回退与备份保护，对网络设备进行第三方软件改装仍存在一定风险，操作前请务必妥善保存原厂配置备份。

---

<a id="english"></a>

## English

### Overview

**ZhangQiong (掌穹)** is a custom touch screen UI, modern web dashboard, and desktop one-click installer built specifically for the **ZTE U60 Pro (MU5250)** 5G mobile router.

- **Interactive Web Demo**: Try both the touch screen UI and desktop/mobile web panels directly in your browser at **[https://u60.umdsgs.com](https://u60.umdsgs.com)**.
- **Works Out of the Box**: The desktop installer bundles official cross-platform ADB binaries and a signed offline firmware package — supporting both **brand-new stock U60 Pro units** and **lossless in-place upgrades** for existing installations.

### 30-second walkthrough

[Download landscape video · 16∶9](assets/demo/zhangqiong-demo-landscape.mp4?raw=true) · [Download portrait video · 9∶16](assets/demo/zhangqiong-demo-portrait.mp4?raw=true) · [User Guide & Icon Reference](docs/guide.en.md) · [Full interface gallery](docs/showcase.md)

### Key Features

#### 1. Unified Touch UI & Web Dashboard
- **4 Glassmorphic Themes & Adjustable Translucency**: Synchronized across the device touch screen and the `192.168.0.1` web UI (desktop & mobile), with custom boot and power-off charging animations.
- **Cellular & Network Tools**: 5G NR / 4G LTE band locking, real-time carrier & signal telemetry (RSRP / RSRQ / SINR), four-layer network checks, automatic DNS failover, read-only event timelines, and low-latency / throughput QoS profiles.
- **Battery Care & Power Management**: 40–60% battery preservation bypass mode, power-bank reverse charging toggle, USB mode control, and thermal monitoring.
- **SMS & Data Ledger**: One-tap OTP copy, optional SMS forwarding (Telegram, Bark, WeCom, Feishu — disabled by default), monthly data cap and auto-reset.

#### 2. Safe, Reversible Desktop Installer (v2.0)
- **One-Click USB Debugging for Brand-New Stock Units**: Automatically supports both direct enablement on earlier firmware and the encrypted stock backup → offline verification & injection → user confirmation → restore & reboot flow on newer firmware (e.g., B31). An unmodified copy of your original stock configuration backup is saved locally for download at any time.
- **Non-Destructive In-Place Installation (Slot A & Slot B)**: Never flashes read-only system partitions. Automatically backs up and disables silent vendor OTA updates to prevent accidental overwrites, and restores them cleanly on full uninstall.
- **10-Minute Safe Trial & Automatic Rollback**: Fresh installs run in a 10-minute trial mode first without modifying boot hooks (power-cycling immediately returns to stock). Confirmed installs automatically roll back to the previous version or stock UI on repeated boot failures.
- **Dedicated Rescue Channel (Wi-Fi SSH :2222)**: Uses a locally generated Ed25519 keypair with TOFU host-key verification so you can maintain or revert the device wirelessly if needed.
- **Bundled Offline Package + Cloud Update Checker & Lossless Upgrade**: Works completely offline with the embedded signed package, and silently checks for newer signed cloud releases when online. Existing devices can be upgraded losslessly in one click while preserving activation, settings, themes, and plugin data — with automatic health check and rollback on failure.
- **Conflict Inspection & Redacted Diagnostics**: Detects leftover third-party startup entries or port conflicts (clickable inspection + one-click backup & quarantine), and exports privacy-redacted diagnostic reports.

### Download & Quick Start

Download the latest release from **[GitHub Releases](https://github.com/lele2580/zhangqiong-MU5250/releases)** or the **[Official Website](https://u60.umdsgs.com)**:

| Platform | Package | Usage |
| --- | --- | --- |
| **macOS** (Universal: Apple Silicon & Intel) | `zhangqiong-0.4.3.8-mac.zip` | Unzip and double-click `掌穹安装器.app` |
| **Windows** (64-bit x64) | `zhangqiong-0.4.3.8-windows.zip` | Unzip and run `掌穹安装器.exe` |
| **Checksums** | `SHA256SUMS` | Verify file integrity via SHA-256 |

#### Steps
1. Connect your ZTE U60 Pro to your computer with a USB-C data cable.
2. Extract the archive and launch the installer (your default browser will automatically open the local guided wizard).
   - **macOS First Launch**: Since this independent release is not yet notarized with a paid Apple Developer ID, if macOS blocks the app, go to **System Settings → Privacy & Security** and click **Open Anyway** (or right-click the app in Finder and choose **Open**).
   - **Windows First Launch**: If SmartScreen prompts, click **More info → Run anyway**.
3. Follow the on-screen wizard:
   - **New Stock Device**: Enter your stock router admin password to enable USB debugging → pass preflight checks → start safe installation → test during the 10-minute trial → confirm to persist.
   - **Existing ZhangQiong Device**: Click **One-Click Lossless Upgrade** to upgrade directly while keeping all settings and activation status intact.

### Trial & Licensing

- **7-Day Free Trial**: Starts automatically when the device first goes online, with all features unlocked.
- **After Trial Expiration**: Core connectivity, Wi-Fi, SMS, battery care, thermal control, data ledger, already-installed plugins, and security updates continue to work indefinitely.
- **Activation Unlocks**: Feature updates and online plugin updates (one license per device, non-transferable).
- [Buy an activation code on Xianyu (闲鱼)](https://m.tb.cn/h.Qb4RhBZ?tk=riQt6tUPbfj). New Year’s Day offer · CNY 29.99 for long-term updates and future access to the source code.

### Privacy & Notices

- Only a one-way hashed device ID and software version (plus activation code during activation) are sent for trial/activation. **IMEI, phone numbers, SMS content, and browsing history are never uploaded.**
- Third-party open-source attributions are listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

### Disclaimer

ZhangQiong is an independent personal project and is not affiliated with or endorsed by ZTE Corporation. Although extensive rollback and backup safeguards are built in, modifying router software always carries inherent risk — please keep your original configuration backup safe.
