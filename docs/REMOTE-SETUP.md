# Remote Setup Guide

Mac Virtual Display creates and manages the device-matched display on the Mac. It is not a streaming client or VPN. Complete the steps below once to build the full remote workflow.

**Setup in your language:** [English](https://ramterstudio.com/mac-virtual-display/setup/) · [한국어](https://ramterstudio.com/mac-virtual-display/ko/setup/) · [日本語](https://ramterstudio.com/mac-virtual-display/ja/setup/) · [中文](https://ramterstudio.com/mac-virtual-display/zh/setup/) · [Deutsch](https://ramterstudio.com/mac-virtual-display/de/setup/) · [Français](https://ramterstudio.com/mac-virtual-display/fr/setup/) · [Español](https://ramterstudio.com/mac-virtual-display/es/setup/)

## 1. Install the companion apps

### On the Mac

| App | Purpose | Download |
|---|---|---|
| Mac Virtual Display | Creates and restores the device-matched Mac display | [Official download](https://ramterstudio.com/mac-virtual-display/) |
| Sunshine | Captures, encodes, and streams the managed display | [Apple silicon DMG](https://github.com/LizardByte/Sunshine/releases/latest/download/Sunshine-macOS-arm64.dmg) · [All releases](https://github.com/LizardByte/Sunshine/releases) |
| Tailscale | Provides a private route to the Mac outside the home | [Download for macOS](https://tailscale.com/download/mac) |

### On Galaxy Fold, Galaxy Tab, or Android

| App | Purpose | Download |
|---|---|---|
| Artemis | Displays the stream and sends touch, keyboard, and pointer input | [Stable nonRoot game APK](https://github.com/ClassicOldSong/moonlight-android/releases/latest/download/artemis-nonRoot_game-release.apk) · [Release notes](https://github.com/ClassicOldSong/moonlight-android/releases/latest) |
| Tailscale | Connects the Android device to the same private network as the Mac | [Google Play](https://play.google.com/store/apps/details?id=com.tailscale.ipn) |

Use the **`artemis-nonRoot_game-release.apk`** build on a normal, non-rooted Galaxy device. Android may ask you to allow installation from the browser or file manager used to open the APK.

### On iPhone Duo or iPad

| App | Purpose | Download |
|---|---|---|
| Moonlight | Displays the stream and sends input from iOS or iPadOS | [App Store](https://apps.apple.com/app/moonlight-game-streaming/id1000551566) |
| Tailscale | Connects the iPhone or iPad to the same private network as the Mac | [Download for iOS](https://tailscale.com/download/ios) |

Tailscale is optional when both devices can already reach each other on the same local network. It is recommended for access outside the home. Mac Virtual Display only reads Tailscale connection status; it does not install Tailscale, sign in, or control the VPN.

## 2. Prepare Sunshine on the Mac

1. Install and open Sunshine.
2. Allow the macOS permissions Sunshine requests, including **Screen Recording** and the input/accessibility permission needed for remote control.
3. Open the Sunshine Web UI at [`https://localhost:47990`](https://localhost:47990) on the Mac.
4. Create the Sunshine Web UI username and password when prompted.
5. Leave Sunshine available while completing the first client pairing.

The local Sunshine page uses HTTPS and may show a browser certificate warning because it is hosted by the Mac itself. Confirm that the address is exactly `localhost:47990` before proceeding.

## 3. Prepare the network

For local-only use, keep the Mac and client on a network where they can reach each other and use the Mac's local IP address.

For access outside the home:

1. Sign in to Tailscale on the Mac and client with the same account, or otherwise place both devices in the same tailnet.
2. Confirm that both devices show as connected.
3. Copy the Mac's Tailscale IPv4 address, normally in the `100.x.x.x` range.
4. Enter only that IP address in Artemis or Moonlight. Do not add `https://` or a port number.

Connect the host Mac by Ethernet whenever possible. This removes one wireless link from the streaming path and usually improves stability.

## 4. Create and pair the remote display

1. Open Mac Virtual Display. For manual setup, select the profile that matches your device.
2. If you are turning on the display yourself, you can enable **Sunshine integration** to stream that display.
3. Click **Turn On** for manual setup, or select **Turn On When a Device Connects** on the Sunshine card for automatic activation.
4. In Artemis or Moonlight, choose **Add PC manually** when the Mac is not discovered automatically.
5. Enter the Mac's Tailscale IP for remote use, or its local IP for local-only use.
6. Select the Mac. The client displays a four-digit PIN.
7. On the Mac, open Sunshine's Web UI, go to **PIN**, enter the code and a recognizable device name, then submit it.
8. Return to the client and open **Desktop**.

### Turn on automatically when you connect

Install Sunshine, leave Mac Virtual Display running, and select **Turn On When a Device Connects** on the Sunshine card. When you open **Desktop** from Moonlight or Artemis, a display sized for your device turns on and becomes the Mac's main display. The first connection shows an error in the client while the display gets ready. Connect again to start streaming.

When you disconnect, the Mac's main display returns immediately. Reconnect within one minute to continue the same session. Otherwise the device's display turns off. Choose **Quit** in the client to turn it off immediately. Displays you turned on yourself stay on.

Sunshine stays running in the background while the option is on.

### Included display profiles

| Device | Native resolution | HiDPI workspace | Refresh rate |
|---|---:|---:|---:|
| Galaxy Z Fold7 | 2184 × 1968 | Looks like 1092 × 984 | 120 Hz |
| Galaxy Z Fold8 | 2448 × 1848 | Looks like 1224 × 924 | 120 Hz |
| Galaxy Z Fold8 Ultra | 2504 × 2256 | Looks like 1252 × 1128 | 120 Hz |
| Galaxy Tab 11-inch | 2560 × 1600 | Looks like 1280 × 800 | 120 Hz |
| Galaxy Tab Plus 12.4-inch | 2800 × 1752 | Looks like 1400 × 876 | 120 Hz |
| Galaxy Tab Ultra 14.6-inch | 2960 × 1848 | Looks like 1480 × 924 | 120 Hz |
| iPhone Duo | 2670 × 1878 | Looks like 1335 × 939 | 120 Hz |
| iPad Pro 11-inch | 2420 × 1668 | Looks like 1210 × 834 | 120 Hz |
| iPad Pro 13-inch | 2752 × 2064 | Looks like 1376 × 1032 | 120 Hz |

For manual setup, choose the matching profile or add a custom display in the picker. The included profiles default to 2× HiDPI at 120 Hz. Under Options, you can choose 60 Hz, use larger text, or keep your current main display.

## Everyday connection order

1. Open Mac Virtual Display. For manual setup, choose a profile and optionally enable **Sunshine integration**.
2. Click **Turn On** for manual setup, or leave **Turn On When a Device Connects** selected.
3. Connect from Artemis or Moonlight.
4. With automatic activation, connect again after the first attempt prepares the display.
5. Click **Turn Off** for a display you started yourself, or choose **Quit** in the client to end an automatic session.

## Tested Galaxy Z Fold8 preset

The following Artemis preset was used successfully with the Fold profile:

| Artemis setting | Value |
|---|---|
| Video resolution | Custom `2448 × 1848` |
| Frame rate | `120 FPS` |
| Video bitrate | `65 Mbps` |
| Video codec | Prefer HEVC |
| Video frame pacing | Balanced |
| Video scale mode | Fit |
| Full screen | On |
| HDR | Off |
| Audio | Stereo |
| Play audio on PC | Off |
| Use Virtual Display | Off |
| Resolution Scale Factor | 100% |
| Auto Invert Resolution | Off |

`Use Virtual Display` is intended for compatible host-side virtual-display integrations. Leave it off when using Mac Virtual Display for the Fold display.

Network conditions vary. If streaming is unstable, lower the bitrate first while keeping the native resolution and refresh rate.

## Touch and keyboard input on Galaxy Fold

Artemis trackpad-style input is convenient for desktop work:

- One-finger movement: move the pointer
- Tap: click
- Two-finger movement: scroll
- Two-finger tap: right-click
- Three-finger tap: show or hide the Android software keyboard

For text input, keep the Fold software keyboard in its English layout. Switch the input source on the Mac when typing Korean or another language. This lets the Mac input method compose the text from ordinary key events.

Directly sending precomposed Korean text from the Android keyboard may not work correctly with the macOS Sunshine host.

## Magic Keyboard trackpad and touch input on iPad

On macOS 27.2 or later, the trackpad on an iPad Magic Keyboard works like a Mac trackpad. The Mac recognizes scrolling and multi-touch gestures directly, and touches on the iPad screen act as touch input on the Mac.

Confirmed with an iPad Pro 11-inch, Magic Keyboard, and Moonlight on macOS 27.2.1.

## Local and remote networking

Tailscale is not required when both devices can reach each other on the same local network. It is recommended for access from outside the home instead of exposing Sunshine through public port forwarding.

Keeping Tailscale available can also provide a consistent host address when a wired Mac and wireless client are not discovered automatically on the same router.

For a more stable stream:

- Connect the Mac to the router by Ethernet when possible.
- Use a strong Wi-Fi connection on the client.
- Check that Tailscale has a direct path when latency is unexpectedly high.
- Reduce bitrate before lowering resolution or frame rate.

## Clamshell workflow

Use this order before leaving the Mac unattended:

1. Connect the Mac to power and Ethernet.
2. Keep the physical display available while turning on the Fold or iPad profile.
3. Confirm that the managed display is active and Sunshine is streaming it.
4. Then turn off the physical monitor or leave the Mac in its tested clamshell arrangement.

If the Mac is closed and the physical monitor is unavailable, do not remotely turn off the only active managed display. Restore a physical display or open the Mac before removing it.

Clamshell and long-term headless behavior can vary by Mac model and macOS version. Test the complete state locally before relying on it away from home.

## Troubleshooting

If a connection stops working, open **Settings → Connection Check** at any time to review Sunshine installation and running status, macOS permissions, the Sunshine web account, paired devices, and Tailscale on one page.

### The stream opens on the wrong display

For a manually started display, turn the profile off, enable **Sunshine integration**, then turn it on again and reconnect. For an automatic session, choose **Quit** in the client, then connect again to start a new session with the device-matched display.

### Artemis shows 60 FPS after selecting 120 FPS

Check that the Mac Virtual Display profile is set to 120 Hz. Check Android or Samsung performance and game-optimization settings. Device-level optimization can limit an app to 60 Hz.

### Keyboard input does not reach the Mac

Open the Android software keyboard with a three-finger tap, select its English layout, and change the language on the Mac instead of sending composed text from Android.

### The connection is unstable

Confirm the host Mac is wired, check the client Wi-Fi or mobile connection, and reduce the Artemis bitrate from `65 Mbps` until the stream is stable.
