# 掌穹功能与界面展示

掌穹为中兴 U60 Pro（MU5250）提供机身触控小屏、电脑和手机网页面板，以及 macOS / Windows 安装器。本页展示公开版 **0.4.3.7** 的界面。截图来自官网互动样机、安装器和插件的离线演示，界面里的网速、设备、短信和诊断记录为示例。

[English gallery](showcase.en.md) · [在线互动样机](https://u60.umdsgs.com) · [功能介绍与系统图标图鉴](guide.md) · [下载 0.4.3.6 横版视频](../assets/demo/zhangqiong-demo-landscape.mp4?raw=true) · [下载 0.4.3.6 竖版视频](../assets/demo/zhangqiong-demo-portrait.mp4?raw=true) · [下载安装器](https://github.com/lele2580/zhangqiong-MU5250/releases/latest)

## 机身触控小屏

在首页看上下行网速、本月流量、电量和在线设备。从顶部下拉进入控制中心，调亮度或切换常用设置。可在控制中心开启双击亮屏。极光、圆环、晨光、素夜四套主题可调通透度，圆环主题用环形进度显示实时下行速度。

[![机身小屏的首页、DNS 修复提示和控制中心](../assets/showcase/screen-home.jpg)](../assets/showcase/screen-home.jpg)

[![快捷控制、数据漫游确认与 Wi-Fi NFC 设置](../assets/showcase/screen-controls.jpg)](../assets/showcase/screen-controls.jpg)

[![极光、圆环、晨光和素夜四套主题的同屏对照](../assets/demo/themes.jpg)](../assets/demo/themes.jpg)

## 联网与排障

- **分享 Wi-Fi**。选择 2.4 GHz 或 5 GHz，让朋友扫码连接。支持 NFC 的手机也可以通过 NFC 一碰连加入网络。需要独立接入时，可以开启访客网络。
- **稳网诊断**。先沿「手机 → 热点 → 移动网 → 互联网」查看链路，再用「一键体检」分别检查热点服务、移动网络、互联网连接和域名解析。四层均正常时，体检页提供单机排查指引。
- **DNS 智能容灾**。可由系统在运营商 DNS 异常时自动使用备用服务器，也能选择固定预设并测试可达性。
- **最近网络事件**。点击首页修复提示可查看进度。点击历史事件可回看检测、切换和恢复的时间线。
- **网络调节**。按需设置 5G / 4G 制式与频段，或选择标准吞吐、智能自动、始终低延迟三种网络优化模式。

[![稳网诊断、四层体检和 DNS 智能容灾](../assets/showcase/screen-network.jpg)](../assets/showcase/screen-network.jpg)

[![最近网络事件、只读处理时间线和稳网诊断](../assets/showcase/screen-events.jpg)](../assets/showcase/screen-events.jpg)

## 电池、流量与短信

- **供电与电池**。查看电量、温度和供电状态，按需使用 40–60% 养护直供、USB 共享或仅充电、充电宝反向供电。
- **流量账本**。查看当月用量，设置流量限额和定日清零。
- **短信**。查看路由器收到的短信，一键复制验证码。短信转发可选，默认关闭。

[![供电与电池、流量账本和短信页面](../assets/showcase/screen-tools.jpg)](../assets/showcase/screen-tools.jpg)

## 电脑和手机网页面板

电脑适合查看实时曲线、蜂窝信号和网络拓扑。手机浏览器也能查看设备状态、管理 Wi-Fi、查询在线客户端和处理短信。主题与机身小屏同步。「概览」可运行网络体检，在「网络优化」查看 DNS 状态和只读事件详情。

[![电脑和手机上的掌穹网页概览](../assets/showcase/web-overview.jpg)](../assets/showcase/web-overview.jpg)

[![电脑上的智能稳网设置与手机上的事件详情](../assets/showcase/web-network.jpg)](../assets/showcase/web-network.jpg)

## 主题、更新与维护

从小屏选择主题和通透度，查看当前版本，检查在线更新。异常时可通过维护入口退回上一版本，安装器还支持导出脱敏诊断包。

[![主题设置、系统与维护和检查更新页面](../assets/showcase/screen-maintenance.jpg)](../assets/showcase/screen-maintenance.jpg)

开机和升级沿用掌穹的品牌动画，关机充电时显示玻璃电池画面。[在官网看开机动效](https://u60.umdsgs.com/#boot)

<img src="../assets/showcase/boot.webp" alt="掌穹开机画面" width="240" />

## 两个预装插件

公开包随附 **测速** 和 **健康报告**，它们会出现在机身小屏的插件页，也可在各自的网页面板打开。

| 测速 | 健康报告 |
| --- | --- |
| 提供省流量和完整模式，可选服务器，保存近期上下行和延迟结果。 | 查看设备体检和异常记录，比如断网、意外重启和温度过高。 |
| [![测速插件页面](../assets/showcase/speedtest.jpg)](../assets/showcase/speedtest.jpg) | [![健康报告插件页面](../assets/showcase/health.jpg)](../assets/showcase/health.jpg) |

## macOS 和 Windows 安装器

**全新原厂设备**通过 USB-C 连接电脑，按向导开启调试、做设备体检，再进入 10 分钟安装安全试用。确认设备正常后，可以设为开机启动；试用期间重启或超时会退回原厂。

**已安装掌穹的设备**可以使用同一个安装器进行无损升级或同版修复，保留既有设置、主题和插件数据。安装器附带签名离线包，也可检查并下载云端新版。

| 设备体检 | 10 分钟安全试用 |
| --- | --- |
| [![安装器显示设备体检通过和原地安装选项](../assets/showcase/installer-check.jpg)](../assets/showcase/installer-check.jpg) | [![安装器显示剩余试用时间及确认或退回选项](../assets/showcase/installer-trial.jpg)](../assets/showcase/installer-trial.jpg) |

想先体验触控和网页操作，可打开 [官网互动样机](https://u60.umdsgs.com)；想逐一查看每个系统图标的含义、触控手势与详细操作，请看 [功能介绍与使用说明](guide.md)。准备装到设备上时，请先看 [安装步骤与授权说明](../README.md#下载与安装)。
