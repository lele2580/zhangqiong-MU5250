# 更新日志 / Changelog

## v0.4.3.9 (2027-01-02)

### 简体中文

- **控制中心一键省电模式**：中排第 1 枚升级为翡翠绿叶片「一键省电模式」，开启后同步切换 CPU 节能调频、压低屏幕亮度并将自动熄屏设为 15 秒（不影响 5G 联网）；关闭后精准还原原有 CPU 策略、亮度与熄屏时长，并与网页端 CPU 策略实时同步。
- **反向供电体验与一键切回正向**：反向给其他设备供电时，状态栏与供电页显示琥珀色向上箭头（不再误显充电闪电），控制中心中排第 4 枚变为琥珀色「切回正向充电」一键入口，网页面板同步显示「反向供电中」。
- **电池养护直供真实生效态**：仅接外接电源且开启时实心蓝亮，拔线预设时显示细蓝环，避免未插电或反充时误导常亮。
- **全屏按钮、热区与诊断修复**：修复控制页访客网络及未插线 USB 卡片无响应；双击亮屏改为纯二态开关；补充移动数据忙态防护与 6 项硬件错误中文提示；修复稳网诊断链路图在 Wi-Fi 关闭时的节点着色偏差；消除极光/素夜两处像素重叠并扩大验证码查看热区。

### English

- **One-Tap Power Saver in Control Center**: Replaced the first middle-row button with an emerald-green Power Saver toggle that switches CPU to powersave, dims brightness, and sets 15 s auto-off (keeping 5G online), cleanly restoring previous settings when turned off and staying synced with the Web Console CPU policy.
- **Improved Reverse Charging UI & One-Tap Switch**: Shows an amber upward arrow in the status bar and power page while reverse-powering, turns the fourth middle-row Control Center button into an amber one-tap switch back to forward charging, and reports reverse charging accurately in the Web Console.
- **Accurate Battery Care State**: Lights solid blue only when plugged in and active, showing a subtle blue ring when armed unplugged.
- **Control & Diagnostics Fixes**: Fixed unresponsive Guest Wi-Fi and unplugged USB tiles on the Control page, made double-tap wake a clean 2-state toggle, added busy guards for mobile data and localized hardware error messages, fixed Diagnostics link map highlighting when Wi-Fi is off, resolved minor overlaps in Aurora/Ink skins, and enlarged the OTP view tap target.

---

## v0.4.3.8 (2027-01-02)

### 中文

- 重拨或切换网络后及时结束旧网络的临时 DNS 修复，清理受管配置并恢复运营商解析。
- 切到次选备用 DNS 后，同步显示实际生效的上游；当前备用 DNS 恢复时及时清除旧告警。
- 后台异常退出重启时先清理残留的受管 DNS 配置与事务文件，确保从原厂状态干净对账。
- 修复空闲监测的状态与待机原因不一致。
- 修复手机网页从网络体检跳到 DNS 设置时，卡片标题被导航栏遮挡的问题。

### English

- Clear temporary DNS from the prior network after redialing or changing networks and return to operator DNS.
- Show the active resolver after secondary failover and clear stale warnings when the current backup resolver recovers.
- Clean leftover managed DNS config and transaction files before restarting an unexpectedly exited backend.
- Keep idle monitoring status in sync with its standby reason.
- Keep the DNS settings card title visible when opening it from Network Check on mobile.

## v0.4.3.7 (2027-01-02)

### 简体中文
- **智能稳网与 DNS 自动容灾**：新增专用 DNS 健康探测器与省电型自动容灾状态机；运营商 DNS 连续超时或间歇丢包时自动切入阿里+腾讯等公共 DNS 备援，支持健康运营商上游保留、双重预检原子切换、失败回滚与运营商恢复后自动回切，同时不干扰外部 53 端口重定向规则。
- **四层一键网络体检**：小屏与网页面板同步提供热点服务、移动网络、互联网连接与域名解析四层逐项体检及真实联网复检，附带客户端单机排查指引。
- **最近网络事件与逐秒处理时间线**：将每次异常与自愈聚合为可点击卡片，点进查看完整逐秒处理步骤与实时进展（支持有界 50 条历史与独立每日统计），四套小屏主题与网页端共享同一事件源。
- **稳网诊断重构与本机受控解析兜底**：小屏四套主题首页新增异常直达提示与入口，稳网诊断主页整合网络体检、DNS 智能容灾与最近网络事件三个独立子页；在线更新、授权同步与短信转发在运营商 DNS 故障时增加受控解析兜底。
- **配套插件升级（`0.6.4`）**：健康报告（`u60-health`）复用后台智能稳网摘要，消除重复公网探测，并改为动态读取小屏插件注册表。

### English
- **Smart Net & Automatic DNS Failover**: Added a dedicated DNS health prober and power-aware automatic failover state machine. When carrier DNS times out or suffers intermittent loss, it fails over to resilient public DNS presets (such as AliDNS + DNSPod) with dual pre-flight verification, atomic reload, rollback on failure, automatic return once carrier DNS recovers, and safe coexistence with external port-53 redirects.
- **4-Layer One-Tap Network Checkup**: Unified on-screen and Web Console diagnostics covering Hotspot, Cellular, Internet connectivity, and DNS resolution with real connectivity verification and per-device troubleshooting guidance.
- **Recent Network Events & Second-by-Second Timeline**: Groups each incident into a clickable card with live and historical step-by-step timelines (50-event bounded history + independent daily statistics), synchronized across all four touch-screen themes and the Web Console.
- **Refreshed Diagnostics & Controlled Local DNS Fallback**: Added home-screen anomaly pills and direct actions across all four themes, reorganized Diagnostics into dedicated Checkup, Smart DNS Failover, and Recent Events subpages, and added controlled fallback DNS resolution for OTA updates, license sync, and SMS forwarding.
- **Companion Plugins (`0.6.4`)**: Upgraded `u60-health` to consume the backend Smart Net summary, eliminating duplicate public probes and reading screen plugin registrations dynamically.

---

## v0.4.3.6 (2027-01-01)

### 简体中文
- 小屏按收件 ID 提示新短信。新信到达时即使立即已读，或恰好有旧信被已读、删除，仍会显示通用横幅。
- 收件箱打开时会刷新新收到的短信，即使短信计数没有变化。
- 更换 NFC 一碰连、双击亮屏、数据漫游和语言图标。

### English
- The screen detects incoming SMS by message ID. The generic banner still appears if the new SMS is read right away or an older message is read or deleted at the same time.
- The open inbox refreshes for new messages even when SMS counts stay the same.
- Gave NFC Quick Connect, Double-tap to wake, Data Roaming and Language distinct icons.

---

## v0.4.3.5 (2027-01-01)

### 简体中文
- 小屏收件箱新增“全部已读”按钮，一键标记收件箱全部未读短信。
- 新短信到达时屏幕顶部自动弹出通用提醒横幅（锁屏隐藏正文与验证码）。
- 短信左滑与详情删除增加消息 ID 复核，避免列表刷新重排导致误删。
- 子页与确认弹窗升级为从触点展开/收回的弹簧玻璃动效。

### English
- Added Mark All Read to the on-screen SMS inbox to clear all unread messages in one tap.
- Added an automatic top notification banner for incoming SMS (hiding sender and content on the lock screen).
- Verified SMS deletion targets by message ID to prevent accidental deletion when the list refreshes.
- Upgraded subpages and confirmation dialogs with origin-anchored spring glass transitions.

---

## v0.4.3.4 (2027-01-01)

### 简体中文
- **小屏控制中心、状态栏、锁屏与密码键盘全面焕新**：
  - 顶部下拉控制中心升级为亮度 + 通透度双垂直液柱滑块（支持液面图标与数字像素级反色双裁切）、2×2 网络快捷圆钮、4 项常用功能圆钮、语言与自动熄屏切换、短信通知预览以及统一虚化背景的玻璃胶囊电源菜单；
  - 状态栏升级为电池内嵌电量数字双裁切高对比显示；锁屏升级为大号时钟 + 网络/电量摘要 + 短信/USB 通知卡片 + 上滑解锁；
  - 优化极光 / 圆环 / 晨光 / 素夜四套主题主页布局、4 标签页（含插件）底栏拖动与控制页 Wi-Fi 快捷入口、扫码连网顶栏 Wi-Fi 快捷按钮；
  - 网页与小屏支持通透度百分比精细双向同步，并向下兼容已有主题配置。
- **小屏短信直接管理**：
  - 后台放开小屏 `sms.delete` 权限，小屏短信列表支持**左滑露出红色删除按钮**，短信详情页新增底部**红色玻璃删除按钮**（均配备防误删二次确认弹窗）。
- **配套插件小程序统一液态玻璃风格与返回键（`0.6.3`）**：
  - 通用插件（`u60-speedtest`、`u60-health`、`u60-more`）升级至 `0.6.3`，全面适配 4 套主题液态玻璃背景、大圆角高光卡片，顶部统一新增 40×40 圆形玻璃 `<` 返回键与无缝顶栏融合；
  - 修复 `u60-more` 动态发现插件卡片时的目录读取权限问题。

### English
- **Overhauled Control Center, Status Bar, Lock Screen & Keypad**:
  - Upgraded the pull-down Control Center with dual vertical liquid-fill sliders for brightness and glass clarity (with pixel-accurate dual-clipped icon/text inversion), 2×2 network quick toggles, 4 utility buttons, language & sleep-timer tiles, compact SMS preview, and a unified blurred liquid-glass power menu;
  - Upgraded the status bar with dual-clipped high-contrast in-battery percentage readout, and redesigned the lock screen with a bold clock, network/battery summary, notification cards, and swipe-up unlock;
  - Refined all four themes (Aurora, Ring, Dawn, Ink), fixed 4-tab (including Plugins) dock tap/drag, added direct Wi-Fi settings access from both Control and QR Share, and enabled precise percentage glass-clarity sync between Web Console and screen.
- **Direct On-Screen SMS Deletion**:
  - Enabled `sms.delete` for the screen UI, adding swipe-left-to-delete on the SMS list and a glass Delete button on SMS detail (both safeguarded by confirmation dialogs).
- **Unified Liquid-Glass Plugin Applets & Back Button (`0.6.3`)**:
  - Upgraded bundled general plugins (`u60-speedtest`, `u60-health`, `u60-more`) to `0.6.3` with 4-theme liquid-glass backdrops, rounded rimmed cards, a unified 40×40 circular glass `<` back button, seamless status-bar blending, and fixed card directory permissions for dynamic plugin discovery.

---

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
