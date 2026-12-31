# 第三方开源许可声明 / Third-Party Open-Source Notices

掌穹安装器发行包中包含以下第三方开源软件组件，完整许可证文本已随每个发行包一并附带（macOS 位于 `掌穹安装器.app/Contents/Resources/licenses/`，Windows 位于解压根目录）。

The ZhangQiong installer distribution bundles the following third-party open-source components. Full license texts are included inside every release archive (`掌穹安装器.app/Contents/Resources/licenses/` on macOS, or the archive root on Windows).

| 组件 / Component | 许可协议 / License | 用途 / Purpose | 附带文件 / Bundled License File |
| --- | --- | --- | --- |
| **Android Platform-Tools (`adb`)** | Apache License 2.0 | USB 调试传输与设备连接（Google 官方原版） / Official USB debugging transport | `ADB-NOTICE.txt` |
| **Dropbear SSH** | MIT License | 独立轻量救援 SSH 服务（`:2222`，由官方源码静态编译） / Standalone rescue SSH daemon | `DROPBEAR-LICENSE.txt` |
| **OpenWrt / BusyBox / OpenSSL**（设备端运行环境 / On-device runtime） | GPL-2.0 / Apache-2.0 | 调用设备原有系统工具链完成校验与服务管理 / System utilities on target device | — |

如对开源许可合规有任何疑问，请通过 [GitHub Issues](https://github.com/lele2580/zhangqiong-MU5250/issues) 联系我们。
For any open-source licensing inquiries, please open an issue in this repository.
