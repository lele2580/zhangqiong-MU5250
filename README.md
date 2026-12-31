<div align="center">
  <img src="assets/logo.svg" width="88" height="88" alt="ZhangQiong Logo" />
  <h1>掌穹 · ZhangQiong (MU5250)</h1>
  <p><strong>中兴 U60 Pro（MU5250）新一代触控小屏、网页面板与全套一键安装器</strong></p>
  <p><strong>Modern Touch UI, Web Dashboard &amp; One-Click Installer for ZTE U60 Pro (MU5250)</strong></p>

  <p>
    <a href="https://u60.umdsgs.com">🌐 官网与在线样机 / Live Demo</a> ·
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

### 30 秒上手演示

掌穹是为中兴 U60 Pro（MU5250）设计的触控小屏和网页管理面板。跟着中文旁白看一遍日常操作。你可以查看网速和流量、下拉调亮度、诊断连接、扫码联网、开启访客网络，也可以试试用圆环显示实时网速。

[![掌穹系统演示封面，点击打开视频文件页](assets/demo/cover.jpg)](assets/demo/zhangqiong-demo-landscape.mp4)

[下载横版 · 16∶9](assets/demo/zhangqiong-demo-landscape.mp4?raw=true) · [下载竖版 · 9∶16](assets/demo/zhangqiong-demo-portrait.mp4?raw=true)

### 界面展示

[查看完整功能与图集](docs/showcase.md)

| 机身小屏 | 网页面板 |
| --- | --- |
| [![小屏首页、控制中心和锁屏](assets/showcase/screen-home.jpg)](docs/showcase.md#机身触控小屏) | [![电脑和手机网页面板](assets/showcase/web-overview.jpg)](docs/showcase.md#电脑和手机网页面板) |
| **联网诊断** | **电脑安装器** |
| [![稳网诊断、扫码连网和访客网络](assets/showcase/screen-network.jpg)](docs/showcase.md#联网与排障) | [![安装器设备体检和安装选项](assets/showcase/installer-check.jpg)](docs/showcase.md#macos-和-windows-安装器) |

### 核心特性

#### 1. 机身小屏、网页面板与配套插件

- **触控小屏**。首页显示网速、流量、电量和在线设备，下拉控制中心可以调亮度。提供极光、圆环、晨光、素夜四套主题，支持通透度调节、双击亮屏，以及定制的开机与关机充电画面。
- **电脑与手机网页面板**。查看实时速率、蜂窝信号、网络拓扑和在线设备，管理 Wi-Fi、客户端和短信。主题与机身小屏同步。
- **网络管理**。支持二维码配网、访客网络、终端到基站的分段诊断、5G / 4G 频段设置和三档网络优化。
- **电池、流量与短信**。提供 40–60% 电池养护直供、反向供电、USB 模式和温度查看。可设置流量限额和定日清零，也能复制短信验证码或开启可选的短信转发。
- **预装插件**。公开版内置测速和健康报告，分别用于测上下行与延迟、查看设备体检及异常记录。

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
| **macOS**（Apple Silicon & Intel 通用） | `zhangqiong-0.4.3.2-mac.zip` | 解压后双击 `掌穹安装器.app` |
| **Windows**（64 位 x64） | `zhangqiong-0.4.3.2-windows.zip` | 解压后双击 `掌穹安装器.exe` |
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

### 隐私与安全承诺

- 试用与激活仅上报由芯片序列号单向换算的设备标识与版本号（及激活码），**绝不上传 IMEI、手机号、短信内容或上网记录**。
- 短信转发功能默认关闭，开启后仅直接发往用户自己填写的 Webhook / 机器人地址。
- 第三方开源组件许可信息见 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)。

### 免责声明

掌穹为个人开发的独立第三方项目，与中兴通讯（ZTE Corporation）无任何官方关联。尽管安装器已设计多重回退与备份保护，对网络设备进行第三方软件改装仍存在一定风险，操作前请务必妥善保存原厂配置备份。

---

### 维护与协作

- 项目维护者 [lele2580](https://github.com/lele2580)
- AI 协作助手 Claude、Gemini、GPT

---

<a id="english"></a>

## English

### Overview

**ZhangQiong (掌穹)** is a custom touch screen UI, modern web dashboard, and desktop one-click installer built specifically for the **ZTE U60 Pro (MU5250)** 5G mobile router.

- **Interactive Web Demo**: Try both the touch screen UI and desktop/mobile web panels directly in your browser at **[https://u60.umdsgs.com](https://u60.umdsgs.com)**.
- **Works Out of the Box**: The desktop installer bundles official cross-platform ADB binaries and a signed offline firmware package — supporting both **brand-new stock U60 Pro units** and **lossless in-place upgrades** for existing installations.

### 30-second walkthrough

See the U60 Pro touch UI and web dashboard in action. The demo covers brightness, connection diagnostics, QR-code Wi-Fi sharing, guest Wi-Fi, connected devices, and the live speed ring. The video has Mandarin narration and Simplified Chinese subtitles.

[Download landscape video](assets/demo/zhangqiong-demo-landscape.mp4?raw=true) · [Download portrait video](assets/demo/zhangqiong-demo-portrait.mp4?raw=true) · [Full feature gallery](docs/showcase.md)

### Key Features

#### 1. Unified Touch UI & Web Dashboard
- **4 Glassmorphic Themes & Adjustable Translucency**: Synchronized across the device touch screen and the `192.168.0.1` web UI (desktop & mobile), with custom boot and power-off charging animations.
- **Cellular & Network Tools**: 5G NR / 4G LTE band locking, real-time carrier & signal telemetry (RSRP / RSRQ / SINR), segmented connection diagnostics, and low-latency / throughput QoS profiles.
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
| **macOS** (Universal: Apple Silicon & Intel) | `zhangqiong-0.4.3.2-mac.zip` | Unzip and double-click `掌穹安装器.app` |
| **Windows** (64-bit x64) | `zhangqiong-0.4.3.2-windows.zip` | Unzip and run `掌穹安装器.exe` |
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

### Privacy & Notices

- Only a one-way hashed device ID and software version (plus activation code during activation) are sent for trial/activation. **IMEI, phone numbers, SMS content, and browsing history are never uploaded.**
- Third-party open-source attributions are listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

### Disclaimer

ZhangQiong is an independent personal project and is not affiliated with or endorsed by ZTE Corporation. Although extensive rollback and backup safeguards are built in, modifying router software always carries inherent risk — please keep your original configuration backup safe.

### Maintenance and credits

- Project maintainer [lele2580](https://github.com/lele2580)
- AI assistance from Claude, Gemini, and GPT
