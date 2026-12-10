<p align="center">
  <img src="assets/icon.png" width="128" height="128" alt="Mac Virtual Display — Native HiDPI virtual displays for remote Mac workflows">
</p>

<h1 align="center">Mac Virtual Display</h1>

<p align="center">
  <strong>Native HiDPI virtual displays for remote Mac workflows</strong><br>
  Create device-matched virtual displays for Galaxy Z Fold, Galaxy Tab, iPhone Duo, and iPad Pro, manage them from the menu bar, and optionally coordinate Sunshine streaming with safe display-layout restore.
</p>

<p align="center">
  <img src="https://img.shields.io/github/v/release/Joowonoil/MacVirtualDisplay?include_prereleases&label=Latest%20Release&color=blue" alt="Latest Release">
  <img src="https://img.shields.io/github/downloads/Joowonoil/MacVirtualDisplay/total?label=GitHub%20Downloads&color=green" alt="GitHub Downloads">
  <img src="https://img.shields.io/badge/Platform-macOS%2014.0+-blue" alt="Platform macOS 14.0+">
  <img src="https://img.shields.io/badge/Architecture-Apple%20Silicon-purple" alt="Apple Silicon">
</p>

<p align="center">
  <a href="https://ramterstudio.com/assets/macvirtualdisplay/MacVirtualDisplay.dmg">Download</a> ·
  <a href="https://github.com/Joowonoil/MacVirtualDisplay/releases">Releases</a> ·
  <a href="https://ramterstudio.com/mac-virtual-display/">Website</a> ·
  <a href="https://github.com/Joowonoil/MacVirtualDisplay/issues">Feedback</a>
</p>

<p align="center">
  <img src="assets/promo.jpg" alt="Mac Virtual Display: your Mac edge to edge on Galaxy Fold, Galaxy Tab, iPhone Duo and iPad" width="900">
</p>

<p align="center">
  <a href="https://github.com/sponsors/Joowonoil"><img src="assets/sponsor-hamster.svg" alt="Feed the hamster: sponsor the developer on GitHub Sponsors" height="74"></a>
</p>

<p align="center">
  <strong>“On macOS 27.2 or later, the iPad Magic Keyboard trackpad and touchscreen are fully supported—just like on a MacBook.”</strong>
</p>

<p align="center">
  <img src="assets/fold8-display-settings.webp" width="62%" alt="Galaxy Z Fold8 showing the device-matched Mac display profile in macOS System Settings">
  <img src="assets/ipad-magic-keyboard.webp" width="35%" alt="iPad Pro with Magic Keyboard controlling a Mac remotely with its trackpad and touchscreen">
</p>

> This is the official release, documentation, and issue-tracking repository for Mac Virtual Display. The application is proprietary; its source code is not published here.

> Download only from this repository or the official RamterStudio website. Development builds are not distributed publicly.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/app-interface-picker-dark.png">
    <img src="assets/app-interface-picker.png" width="900" alt="Mac Virtual Display menu bar interface with the device picker, custom display and display options, Sunshine status, and Tailscale status">
  </picture>
</p>

## Why Mac Virtual Display?

Remote-streaming quality depends on the Mac rendering a display that matches the client device. A mismatched physical monitor can introduce letterboxing, scaling, or an awkward desktop size.

Mac Virtual Display creates tested HiDPI profiles for remote devices and keeps the display workflow in one menu bar app.

## Display Profiles

| Device | Native resolution | HiDPI workspace | Refresh rate |
|---|---:|---:|---:|
| **Galaxy Z Fold7** | 2184 × 1968 | Looks like 1092 × 984 | 120 Hz |
| **Galaxy Z Fold8** | 2448 × 1848 | Looks like 1224 × 924 | 120 Hz |
| **Galaxy Z Fold8 Ultra** | 2504 × 2256 | Looks like 1252 × 1128 | 120 Hz |
| **Galaxy Tab 11-inch** | 2560 × 1600 | Looks like 1280 × 800 | 120 Hz |
| **Galaxy Tab Plus 12.4-inch** | 2800 × 1752 | Looks like 1400 × 876 | 120 Hz |
| **Galaxy Tab Ultra 14.6-inch** | 2960 × 1848 | Looks like 1480 × 924 | 120 Hz |
| **iPhone Duo** | 2670 × 1878 | Looks like 1335 × 939 | 120 Hz |
| **iPad Pro 11-inch** | 2420 × 1668 | Looks like 1210 × 834 | 120 Hz |
| **iPad Pro 13-inch** | 2752 × 2064 | Looks like 1376 × 1032 | 120 Hz |

Each profile stays separate so every client can use its own native aspect ratio and HiDPI workspace.

Is your device not listed? Add a custom display with your own resolution, with or without HiDPI.

## Real-world Setups

<table>
  <tr>
    <td><img src="assets/fold8-remote-workflow.webp" alt="Mac workspace streamed full-screen to Galaxy Z Fold8" width="100%"></td>
    <td><img src="assets/ipad-remote-keyboard.webp" alt="Mac workspace streamed to iPad Pro with a keyboard and trackpad" width="100%"></td>
  </tr>
  <tr>
    <td align="center"><strong>Galaxy Z Fold8</strong><br>Full-screen remote workspace</td>
    <td align="center"><strong>iPad Pro 11-inch</strong><br>Keyboard and trackpad workflow</td>
  </tr>
  <tr>
    <td><img src="assets/fold8-live-portrait.webp" alt="Galaxy Z Fold8 running the Mac display profile from a portrait angle" width="100%"></td>
    <td><img src="assets/ipad-magic-keyboard.webp" alt="iPad Pro with Magic Keyboard controlling a Mac remotely with its trackpad and touchscreen" width="100%"></td>
  </tr>
  <tr>
    <td align="center"><strong>Galaxy Z Fold8</strong><br>Portrait-angle device view</td>
    <td align="center"><strong>iPad Pro 11-inch + Magic Keyboard</strong><br>Trackpad and touch on macOS 27.2+</td>
  </tr>
  <tr>
    <td colspan="2" align="center"><img src="assets/fold8-live-angle.webp" alt="Galaxy Z Fold8 running the Mac display profile from a landscape angle" width="50%"></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><strong>Galaxy Z Fold8</strong><br>Landscape-angle device view</td>
  </tr>
</table>

## Features

### Native HiDPI Virtual Displays

Create a crisp device-matched macOS workspace without depending on an always-on physical monitor.

### One-Click Profile Control

Choose a profile and turn its virtual display on or off directly from the menu bar.

### Custom Displays and Display Options

Add your own resolution next to the included profiles. Each display can run at 120 Hz or 60 Hz, use larger text, and either become the main display or stay an extended one.

### iPad Magic Keyboard Trackpad and Touch

On macOS 27.2 or later, the trackpad on an iPad Magic Keyboard works like a Mac trackpad. The Mac recognizes scrolling and multi-touch gestures directly, and touches on the iPad screen act as touch input on the Mac.

### Safe Display-Layout Restore

The app saves the existing display arrangement before activation and restores it when the managed display is turned off or the app quits.

### Only-Display Warning

If the virtual display is the only display, as on a closed-lid Mac, the app asks before turning it off or quitting so remote access is not cut off by accident.

### Open at Login

Start the app when you log in and, if you want, turn the last display back on. This works after you log in to macOS.

### Shortcuts Actions

Turn On Display, Turn Off Display, Toggle Display, and Get Display Status are available in the Shortcuts app.

### Optional Sunshine Integration

For a display you turn on yourself, enable Sunshine integration to stream the selected display. The menu shows whether Sunshine is running. When you turn off the display, the app stops Sunshine only if it started it.

### Turn On When a Device Connects

Select **Turn On When a Device Connects** on the Sunshine card in the menu bar app. When you connect from Moonlight or Artemis, a display sized for your device turns on and becomes the Mac's main display. On the first connection, the client shows an error while the display gets ready. Connect again to start streaming.

When you disconnect, the Mac's main display returns immediately. Reconnect within one minute to continue the same session. Otherwise the device's display turns off. Choosing **Quit** in the client turns it off immediately. A display you turned on yourself stays on.

Install Sunshine and keep Mac Virtual Display running. Sunshine stays running in the background while the option is on.

### Connection Check

Open **Settings → Connection Check** any time, including when a connection stops working. One page shows whether Sunshine is installed and running, macOS permissions, the Sunshine web account, paired devices, and Tailscale status.

### Keep Mac Awake

**Keep Mac Awake** in Settings is off by default. Turn it on to prevent idle sleep while a display is on, or while the app is waiting for a device and the Mac is connected to power.

### Read-Only Tailscale Status

See whether Tailscale is connected without giving Mac Virtual Display control over the Tailscale account or VPN lifecycle.

### Sunshine Setup Guidance

If Sunshine is not detected, the app explains that virtual displays still work independently and links to the official Sunshine download page.

## Typical Remote Workflow

1. For manual setup, select the profile that matches your device and optionally enable Sunshine integration.
2. Click **Turn On**, or select **Turn On When a Device Connects** on the Sunshine card to let the client turn on a matching display.
3. Connect from Moonlight or Artemis on the local network or through Tailscale.
4. With automatic activation, connect again after the first attempt prepares the display.
5. When finished, click **Turn Off** for a display you started yourself, or choose **Quit** in the client to end an automatic session.

## Remote Setup Guide

**Setup in your language:** [English](https://ramterstudio.com/mac-virtual-display/setup/) · [한국어](https://ramterstudio.com/mac-virtual-display/ko/setup/) · [日本語](https://ramterstudio.com/mac-virtual-display/ja/setup/) · [中文](https://ramterstudio.com/mac-virtual-display/zh/setup/) · [Deutsch](https://ramterstudio.com/mac-virtual-display/de/setup/) · [Français](https://ramterstudio.com/mac-virtual-display/fr/setup/) · [Español](https://ramterstudio.com/mac-virtual-display/es/setup/)

Mac Virtual Display manages the Mac display; Sunshine, Artemis or Moonlight, and Tailscale remain separate companion apps.

| Client device | Streaming client | Display profile |
|---|---|---|
| Galaxy Z Fold or Galaxy Tab / Android | Artemis | Matching Galaxy profile |
| iPhone Duo / iOS | Moonlight | iPhone Duo profile |
| iPad Pro / iPadOS | Moonlight | Matching iPad profile |

**New to this setup?** Follow the [Remote Setup Guide](docs/REMOTE-SETUP.md) from companion-app downloads through Sunshine pairing, Tailscale access, the tested Fold8 preset, touch and keyboard input, and clamshell precautions.

## System Requirements

- **macOS 14.0+**
- Apple silicon Mac
- Sunshine is optional for manual display control and required for compatible streaming clients
- Turn On When a Device Connects needs Sunshine and Mac Virtual Display running, and keeps Sunshine running while it is on
- Tailscale is optional for local use and recommended for remote access outside the home network

## Installation

1. Download the signed and notarized [Mac Virtual Display DMG](https://ramterstudio.com/assets/macvirtualdisplay/MacVirtualDisplay.dmg) or use the [GitHub Releases](https://github.com/Joowonoil/MacVirtualDisplay/releases) page.
2. Open the DMG and drag MacVirtualDisplay to the **Applications** folder.
3. Launch Mac Virtual Display. It runs from the macOS menu bar.

Release checksums are published in [SHA256SUMS.txt](SHA256SUMS.txt).

Do not download development builds or repackaged copies from third-party sources.

## Privacy

Mac Virtual Display does not include analytics, tracking, or telemetry. Display profiles, layout backups, Sunshine integration, and Tailscale status checks are handled locally on the Mac.

The app may contact the RamterStudio update feed when update checks are enabled. External links open only after an explicit user action.

## Source Code

Mac Virtual Display is proprietary software. This public repository contains release information, documentation, issue tracking, and approved product assets only. The application source code is maintained in a separate private repository.

## License

Mac Virtual Display and the materials in this repository are proprietary. See [LICENSE](LICENSE) for details.

## Feedback

If you have an issue or feature request, please [open an issue](https://github.com/Joowonoil/MacVirtualDisplay/issues) or email [ramterstudio@gmail.com](mailto:ramterstudio@gmail.com).

---

<p align="center">
  Made by <a href="https://ramterstudio.com">RamterStudio</a>
</p>
