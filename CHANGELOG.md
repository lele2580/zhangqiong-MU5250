# 更新日志 / Changelog

## v0.4.3.3 (2027-01-01)

### 简体中文
- **升级动画顺滑优化与双端统一**：
  - 优化 `u60-bootsplash --update` 最短播放与「更新完成」停留时长，解决后台秒启导致升级动画一闪而过的问题，液体涨满与文字过渡更从容完整；
  - 电脑端掌穹安装器一键无损升级现已同步触发同一套小屏「正在完成更新」动画；
  - 预置动态通用「更多插件」入口（`u60-more`），自动发现后续安装的所有小屏插件；
  - 放宽小屏交接等待上限，确保更新动画零黑屏无缝切回新版主界面。

### English
- **Smoother Update Animation & Installer Parity**:
  - Added a smooth minimum playback duration and brief completion hold to `u60-bootsplash --update` so the glass-tube animation no longer flashes past when the backend starts quickly;
  - Desktop installer lossless upgrades now trigger the same on-device "Finishing update" animation;
  - Extended handoff grace time for a seamless zero-black-screen transition back into the new UI.

---

## v0.4.3.2 (2027-01-01)

### 简体中文
- **通用插件原生化与包体积瘦身**：
  - 对外发行包精简为仅包含 **测速（`u60-speedtest`）** 与 **健康报告（`u60-health`）** 两个掌穹原生通用插件（`0.6.1`），安装包体积大幅缩小、结构更纯净；
  - 新机安装时自动预装并启动这两个通用插件，直接向掌穹小屏注册插件页卡片；
  - 已安装旧版设备的用户升级至 `0.4.3.2` 后，会自动将通用插件升级至掌穹原生版并热重载小屏插件页。
- **授权策略统一**：激活策略统一为一码一机（不支持换绑）。

### English
- **Native General Plugins & Leaner Package**:
  - Streamlined the public release to bundle only the two native ZhangQiong general plugins (`0.6.1`): **Speed Test (`u60-speedtest`)** and **Health Report (`u60-health`)**, significantly reducing archive size;
  - Automatically pre-installs both general plugins and registers their touch-screen plugin cards on fresh installs;
  - Existing devices upgrading to `0.4.3.2` automatically migrate these plugins to the native ZhangQiong paths and hot-reload the screen plugin hub.
- **Licensing**: Unified to one activation code per device (non-transferable).

---

## v0.4.3.1 (2027-01-01)

### 简体中文
- **全新原厂 U60 Pro 一键安装器 v2.0**：
  - 内置官方 macOS（Universal）/ Windows（x64）ADB 工具，零依赖开箱即用；
  - 支持全新原厂机两段式一键开启 USB 调试（自动兼容旧固件直开与 B31 等新固件备份恢复二次确认，并自动保存原厂原始备份）；
  - 支持 A 槽与 B 槽当前槽原地安全安装，不刷写只读分区；
  - 默认自动备份并关闭中兴原厂静默自动升级，同时部署独立 Wi-Fi 救援 SSH（`:2222`，仅 Ed25519 公钥认证）；
  - 新增安装器内置离线包 + 云端自动查新下载缓存与包源切换；
  - 新增已安装设备一键无损升级与同版修复（保留激活状态、密码、主题与插件配置，带 60 秒健康检查与失败自动回退）；
  - 新增系统冲突检测详情弹窗与一键备份隔离（完整保护中兴原厂 BSP 脚本与掌穹自启项）；
  - 新增一键导出脱敏诊断包。
- **掌穹系统本体 0.4.3.1**：
  - 全面统一独立掌穹架构、配置接口与前端状态管理，清理历史遗留兼容路径；
  - 小屏、后台与配套插件统一升级至 `0.4.3.1` 并通过全套断网仿真与实机无损升级验证。

### English
- **All-New Desktop Installer v2.0 for Brand-New Stock U60 Pro (MU5250)**:
  - Bundles official macOS (Universal) and Windows (x64) ADB binaries for offline out-of-the-box setup;
  - Adds two-stage one-click USB debugging unlock for stock units (supporting both direct enablement and newer B31 encrypted backup/restore with user confirmation and local stock backup preservation);
  - Supports non-destructive in-place installation on both Slot A and Slot B without flashing read-only partitions;
  - Automatically backs up and disables silent vendor OTA updates, and deploys an isolated Ed25519-only Wi-Fi Rescue SSH channel (`:2222`);
  - Adds bundled offline firmware package + automatic cloud update checker, verified download cache, and source switching;
  - Adds one-click lossless upgrade and same-version repair for existing devices (preserving activation, settings, themes, and plugins, with a 60s health check and automatic rollback on failure);
  - Adds clickable conflict inspection with one-click backup & quarantine, plus redacted diagnostic export.
- **ZhangQiong Core v0.4.3.1**:
  - Unified native architecture across touch UI, backend daemon, web panel, and companion plugins; verified via end-to-end containerized simulations and live device upgrades.

---

## v0.4.2
- **中文**：开机画面换成掌穹品牌视觉；支持小屏扫码直接激活。
- **English**: Updated boot splash to ZhangQiong branding; added on-screen QR code activation.

## v0.4.1
- **中文**：在线更新切换至全新分发下载服务器。
- **English**: Migrated OTA downloads to the new release distribution server.

## v0.4.0
- **中文**：后台全面重写；加入 7 天全功能免费试用与激活机制。
- **English**: Complete backend rewrite; introduced 7-day full-feature free trial and licensing.

## v0.3.9.9
- **中文**：四套全新玻璃主题上线，小屏、网页面板与插件视觉全面统一。
- **English**: Introduced four new glassmorphic themes unified across touch screen, web panel, and plugins.
