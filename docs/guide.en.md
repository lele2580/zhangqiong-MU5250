# ZhangQiong (MU5250) Feature Guide & User Manual

> Version: **0.4.3.8** · [简体中文使用说明](guide.md) · [Interactive Demo & Web Guide](https://u60.umdsgs.com/guide.html) · [Interface Gallery](showcase.en.md) · [Back to README](../README.en.md)

This manual explains every system icon, status bar indicator, touch gesture, web dashboard panel, installation/upgrade flow, licensing rule, and recovery procedure for **ZhangQiong** on the **ZTE U60 Pro (MU5250)**.

---

## Contents

1. [System Icon Reference](#1-system-icon-reference)
   - [1.1 Top Status Bar](#11-top-status-bar)
   - [1.2 Bottom Navigation Dock](#12-bottom-navigation-dock)
   - [1.3 Control Center Icons (Swipe Down)](#13-control-center-icons-swipe-down)
   - [1.4 Control, Tools & Common Feature Icons](#14-control-tools--common-feature-icons)
   - [1.5 Web Dashboard (`192.168.0.1`) & Built-in Plugins](#15-web-dashboard-19216801--built-in-plugins)
2. [Touch Gestures & Shortcuts](#2-touch-gestures--shortcuts)
3. [Core Features](#3-core-features)
4. [Installation, Upgrade, Trial & Activation](#4-installation-upgrade-trial--activation)
5. [Rescue Channel, Revert to Stock & Troubleshooting](#5-rescue-channel-revert-to-stock--troubleshooting)

---

## 1. System Icon Reference

> **Active State Hint**: Circular quick toggles glow **solid blue** when enabled and remain translucent when off.

### 1.1 Top Status Bar

<p align="center">
  <img src="../assets/icons/status-bar-legend-en.svg" alt="ZhangQiong top status bar legend" width="640" />
</p>

| # | Element | Meaning & Interaction |
| --- | --- | --- |
| 1 | **4-bar Cellular Signal** | Lit bars show current cellular strength (0–4). |
| 2 | **Network Type & Band** | Shows `5G`, `5G+`, or `4G` plus primary band (e.g., `n41`, `n78`). Accent color = online, green = **5G-A** active, amber = weak/offline/no SIM. **Tap the left status area to jump straight to Connection Diagnostics.** |
| 3 | **Clock** | Auto-synced 24-hour clock (`HH:MM`). |
| 4 | **Power Direction Indicator** | **Green bolt** = external power connected (charging or Battery Care bypass); **amber up-arrow** = reverse charging another device; hidden on battery. |
| 5 | **Battery Pill & Number** | Remaining battery percentage (`0–100`, or `—` when unavailable) with proportional fill. |

---

### 1.2 Bottom Navigation Dock

| Icon | Label | Description |
| :---: | --- | --- |
| <img src="../assets/icons/home.svg" width="28" height="28" alt="Home" /> | **Home** | Live download/upload speeds, speed curve, monthly usage, battery status, and client count. |
| <img src="../assets/icons/sliders.svg" width="28" height="28" alt="Control" /> | **Control** | 2×2 wireless toggles, Connection Diagnostics, Power, Wi-Fi, USB, and quick theme switcher. |
| <img src="../assets/icons/grid.svg" width="28" height="28" alt="Tools" /> | **Tools** | SMS inbox with latest OTP highlight, monthly data ledger, plugin shortcuts, and System & Maintenance. |
| <img src="../assets/icons/dev.svg" width="28" height="28" alt="Plugins" /> | **Plugins** | Registered touch-screen plugins (bundled with Speed Test & Health Report; dynamically discovers additional plugins). |
| <img src="../assets/icons/qr.svg" width="28" height="28" alt="Share" /> | **Share** | One-tap Wi-Fi QR code sharing with instant 5 GHz / 2.4 GHz switching. |

> **Theme Dock Variations**: *Aurora* and *Ink* show full icons with labels; *Ring* uses a compact pill plus a standalone QR button on the right; *Dawn* uses centered page dots with QR and Wi-Fi buttons placed directly on the Home screen.

---

### 1.3 Control Center Icons (Swipe Down)

Swipe down from the top edge of any main page to open Control Center; tap outside or the bottom bar to dismiss.

| Icon | Name | Position | Meaning & Action |
| :---: | --- | --- | --- |
| <img src="../assets/icons/wifi.svg" width="28" height="28" alt="Wi-Fi" /> | **Wi-Fi Hotspot** | 2×2 · Top-Left | Toggle the router Wi-Fi hotspot (with confirmation dialog to prevent accidental disconnects). |
| <img src="../assets/icons/tower.svg" width="28" height="28" alt="Mobile Data" /> | **Mobile Data** | 2×2 · Top-Right | Toggle cellular data connectivity on/off. |
| <img src="../assets/icons/nfc.svg" width="28" height="28" alt="NFC Quick Connect" /> | **NFC Quick Connect** | 2×2 · Bottom-Left | Tap an NFC-enabled phone against the router to join Wi-Fi without typing a password. |
| <img src="../assets/icons/roam.svg" width="28" height="28" alt="Data Roaming" /> | **Data Roaming** | 2×2 · Bottom-Right | Toggle roaming data. **Shows a confirmation dialog before enabling** to prevent accidental roaming charges. |
| <img src="../assets/icons/sun.svg" width="28" height="28" alt="Brightness" /> | **Screen Brightness** | Vertical Slider · Left | Drag up/down to adjust screen backlight brightness (displays live `%` while dragging). |
| <img src="../assets/icons/eye.svg" width="28" height="28" alt="Glass Density" /> | **Glass Translucency** | Vertical Slider · Right | Drag up/down to tune glass opacity (Clear ↔ Dense), synced with the web dashboard. |
| <img src="../assets/icons/leaf.svg" width="28" height="28" alt="Power Saver" /> | **Power Saver** | Middle Row · #1 | Lit green when active: switches CPU to powersave, dims brightness, and sets 15 s auto-off (keeps 5G online); tapping again restores previous settings. |
| <img src="../assets/icons/doubleTap.svg" width="28" height="28" alt="Double-tap to wake" /> | **Double-tap to Wake** | Middle Row · #2 | Binary toggle for waking the screen by double-tapping while asleep. |
| <img src="../assets/icons/lock.svg" width="28" height="28" alt="Sleep / Lock Now" /> | **Sleep / Lock Now** | Middle Row · #3 | Turns off the display immediately (and locks the screen if a PIN is configured). |
| <img src="../assets/icons/bolt.svg" width="28" height="28" alt="Battery Care / Switch to Charge" /> | **Battery Care / Reverse Swap** | Middle Row · #4 | Toggles 40–60% Battery Care bypass (solid blue when active on power, blue ring when armed on battery). During reverse charging it turns into an amber up-arrow: tap once to switch back to charging this device. |
| <img src="../assets/icons/language.svg" width="28" height="28" alt="Language" /> | **Language** | Lower Card · Left | Instantly switches UI language between Simplified Chinese and English. |
| <img src="../assets/icons/timer.svg" width="28" height="28" alt="Auto-off" /> | **Auto-off Timer** | Lower Card · Right | Cycles screen auto-off timeout: `15 s → 30 s → 60 s → 2 min → Never`. |
| <img src="../assets/icons/msg.svg" width="28" height="28" alt="Notification Card" /> | **Notification Card** | Bottom Card | Green bubble = unread SMS alert; blue shield = system/network alert. Tap to open. |
| <img src="../assets/icons/power.svg" width="28" height="28" alt="Power Menu" /> | **Power Menu** | Bottom Center | Opens Safe Restart / Safe Power Off / Cancel menu. |

> **Key Difference**: In the swipe-down **Control Center**, the 2×2 bottom-right button is **Data Roaming** (<img src="../assets/icons/roam.svg" width="16" height="16" alt="Data Roaming" />). On the **Control** tab page, that same 2×2 bottom-right slot is **Guest Wi-Fi** (<img src="../assets/icons/dev.svg" width="16" height="16" alt="Guest Wi-Fi" />) for quick visitor access.

---

### 1.4 Control, Tools & Common Feature Icons

| Icon | Name | Location | Description |
| :---: | --- | --- | --- |
| <img src="../assets/icons/dev.svg" width="28" height="28" alt="Guest Wi-Fi" /> | **Guest Wi-Fi** | Control 2×2 · Bottom-Right | Quickly toggle an isolated guest Wi-Fi network. |
| <img src="../assets/icons/shield.svg" width="28" height="28" alt="Diagnostics" /> | **Diagnostics** | Control Page | Shows the `Phone → Hotspot → Cellular → Internet` path and opens Quick Check, Smart DNS, or Network Events, RAT mode, band lock, and QoS boost. |
| <img src="../assets/icons/bolt.svg" width="28" height="28" alt="Power" /> | **Power & Battery** | Control Page | Battery level, current, battery/CPU thermals, 40–60% care bypass, and power-bank output. |
| <img src="../assets/icons/usb.svg" width="28" height="28" alt="USB" /> | **USB Mode** | Control Page | Switch between Auto-share, Charge only, or ADB debugging and USB-C power direction. |
| <img src="../assets/icons/msg.svg" width="28" height="28" alt="Messages" /> | **Messages** | Tools Page | Highlights latest OTP code; supports swipe-left delete, ID-verified delete, and Mark All Read. |
| <img src="../assets/icons/chart.svg" width="28" height="28" alt="Traffic" /> | **Data Ledger** | Tools Page | Tracks monthly/session usage with data caps, custom reset day, and auto-cutoff. |
| <img src="../assets/icons/paint.svg" width="28" height="28" alt="Theme" /> | **Theme** | Control / Web | Switch Aurora, Ring, Dawn, or Ink themes, glass density, brightness, and double-tap wake. |
| <img src="../assets/icons/gear.svg" width="28" height="28" alt="System & Maintenance" /> | **System & Maintenance** | Tools Page | Screen lock PIN, redacted device IDs, Lost & Found info, OTA update check, and rescue status. |
| <img src="../assets/icons/sync.svg" width="28" height="28" alt="Safe Restart" /> | **Restart / Refresh** | Power Menu / Web | Safe device reboot or status refresh. |
| <img src="../assets/icons/trash.svg" width="28" height="28" alt="Delete" /> | **Delete SMS** | SMS List / Detail | Swipe left on a message or delete from detail view with ID double-check. |

---

### 1.5 Web Dashboard (`192.168.0.1`) & Built-in Plugins

Connect to your U60 Pro Wi-Fi and open `http://192.168.0.1` on desktop or mobile. Theme and glass density stay synchronized with the device screen.

| Icon | Page / Plugin | Description |
| :---: | --- | --- |
| <img src="../assets/icons/home.svg" width="28" height="28" alt="Overview" /> | **Overview** | Live throughput chart, 5GA/5G carrier telemetry, battery/CPU thermals, network topology, and online devices. |
| <img src="../assets/icons/tower.svg" width="28" height="28" alt="Cellular" /> | **Cellular** | Carrier aggregation, RSRP / RSRQ / SINR metrics, custom 5G/4G band lock, and carrier dial settings. |
| <img src="../assets/icons/rocket.svg" width="28" height="28" alt="Network Boost" /> | **Network Optimization** | Switch between Standard Throughput, Smart Auto, and Always Low Latency profiles. |
| <img src="../assets/icons/wifi.svg" width="28" height="28" alt="Wireless" /> | **Wireless** | Manage 5 GHz / 2.4 GHz, band steering, Guest Wi-Fi, NFC Quick Connect, Wi-Fi 5 compatibility, and SSID/password. |
| <img src="../assets/icons/dev.svg" width="28" height="28" alt="Clients" /> | **Clients** | Inspect connected clients and bands; block or unblock devices as needed. |
| <img src="../assets/icons/msg.svg" width="28" height="28" alt="Messages" /> | **SMS & Forwarding** | Manage inbox messages and configure optional SMS forwarding (Telegram, Bark, WeCom, Feishu — off by default). |
| <img src="../assets/icons/sliders.svg" width="28" height="28" alt="Device" /> | **Device** | Manage battery care, reverse charging, USB modes, data ledger, auto-off timer, and Lost & Found. |
| <img src="../assets/icons/gear.svg" width="28" height="28" alt="Maintenance" /> | **Maintenance & About** | Check version & changelog, enter 16-digit activation code, run OTA updates, and view rescue/diagnostic info. |
| <img src="../assets/icons/rocket.svg" width="28" height="28" alt="Speed Test" /> | **Speed Test (Bundled)** | Data-saver and full speed tests with server selection and history logs. |
| <img src="../assets/icons/heart.svg" width="28" height="28" alt="Health Report" /> | **Health Report (Bundled)** | Audits uptime health and logs disconnects, unexpected reboots, or thermal throttling. |

---

## 2. Touch Gestures & Shortcuts

- **Swipe down from top**: Open Control Center from any main tab.
- **Swipe left/right or tap dock**: Switch smoothly between Home, Control, Tools, and Plugins.
- **Tap left side of status bar**: Open Diagnostics. Tap the DNS repair notice on the home screen to view progress.
- **Double-tap while asleep**: Wake the screen when *Double-tap to wake* is enabled.
- **Swipe up on lock screen**: Open PIN keypad if enabled; lock screen notifications keep SMS contents private until unlocked.
- **Incoming SMS banner & swipe-left delete**: New incoming messages are detected by message ID and show a generic top banner; inbox supports swipe-left deletion, ID-verified detail deletion, and one-tap *Mark all read*.

---

## 3. Core Features

1. **Band Locking & Diagnostics**: Lock specific 5G NR / 4G LTE bands or revert to *All bands* + *5G/4G Auto* anytime.
2. **40–60% Battery Care Bypass**: Ideal for desktop/always-plugged-in use; bypasses continuous charging to reduce battery swelling and wear.
3. **Monthly Data Ledger**: Set monthly quotas, custom billing reset days, warning thresholds, and optional auto-cutoff.
4. **SMS OTP & Privacy-First Forwarding**: Latest verification code stands out in Tools; SMS forwarding is disabled by default and sends directly only to your configured webhook/bot.
5. **Dynamic Plugin Support**: Ships with *Speed Test*, *Health Report*, and dynamic *More Plugins* discovery.

---

## 4. Installation, Upgrade, Trial & Activation

1. **Brand-New Stock U60 Pro**: Download the macOS or Windows installer from [Releases](https://github.com/lele2580/zhangqiong-MU5250/releases) or [u60.umdsgs.com](https://u60.umdsgs.com) → connect via USB-C → follow the wizard to enable USB debugging (with automatic unmodified stock backup) → pass preflight checks → install in-place without flashing read-only partitions → verify during the **10-minute safe trial** → click **Confirm & Persist**.
2. **Lossless Upgrades**: Update directly via on-device OTA (*Tools → System & Maintenance → Check for Updates*) or connect to the desktop installer for a **One-Click Lossless Upgrade** (preserves activation, settings, themes, and plugin data, with 60-second health verification and automatic rollback).
3. **7-Day Free Trial & Activation**: Full features unlock automatically for 7 days on first online connection. After expiration, core internet, Wi-Fi, SMS, battery care, data ledger, installed plugins, and security updates remain usable indefinitely. Activate via QR scan (*About → Activate*) or entering a 16-digit code in *Maintenance & About* (one code per device, non-transferable).

---

## 5. Rescue Channel, Revert to Stock & Troubleshooting

- **Wi-Fi Rescue SSH (`:2222`)**: Uses locally generated Ed25519 keys + host-key verification for cable-free recovery and redacted diagnostic export.
- **Automatic Rollback**: Two consecutive boot failures automatically roll back to the previous version or stock UI.
- **Pause & Revert / Full Uninstall**: Use the desktop installer to pause (keeps files & activation) or fully uninstall (restores stock UI and stock auto-update settings, then cleans up ZhangQiong files).
- **Wi-Fi connects, but pages do not load?** Open Quick Check from Diagnostics on the device or Overview in the web panel to check the hotspot, cellular link, internet, and DNS separately. If only one phone is affected and all checks pass, review the Wi-Fi and private DNS settings on that phone. On the web panel, Smart DNS and Network Events are under Network.
- **No signal after band locking?** Open *Control → Diagnostics → Custom Band Lock* (or Web *Cellular*) and reset to *All bands* and *5G/4G Auto*.
- **Older devices can't see Wi-Fi?** Enable *2.4 GHz* under Web *Wireless*, disable *Band Steering*, or enable *Wi-Fi 5 Compatibility*.
- **Installer cannot detect device?** Use a data-capable USB-C cable, close other ADB processes, and run the stock USB debugging wizard first on brand-new units.

---

👉 Try the live interactive simulator anytime at **[u60.umdsgs.com/guide.html](https://u60.umdsgs.com/guide.html)**.
