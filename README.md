<div align="center">

<img src="docs/screenshots/banner.png" alt="Bezel: your Android phone, on your Mac" width="100%">

<br>

![macOS](https://img.shields.io/badge/Mac%20app-macOS-black?logo=apple&logoColor=white)
![Android](https://img.shields.io/badge/Phone%20app-Android-3DDC84?logo=android&logoColor=white)
![Version](https://img.shields.io/badge/version-v117-D14B4B)

### [⬇️ Download for Mac](https://github.com/shadow011-dev/bezel-app/releases/latest/download/Bezel-mac.zip) &nbsp;·&nbsp; [⬇️ Download for Android](https://github.com/shadow011-dev/bezel-app/releases/latest/download/Bezel-android.apk)

[All releases](https://github.com/shadow011-dev/bezel-app/releases) · [Features](#features) · [Screenshots](#screenshots) · [Install](#install)

</div>

---

## What is Bezel?

Bezel is a Mac app and an Android app that work as a pair, so your phone feels like part of your Mac.

On the Mac you can mirror and control the phone, browse its files and photos, and use its camera as a webcam. On the phone you can control the Mac: play and pause media, lock it, change brightness and volume, and use the phone as a trackpad and keyboard.

## Features

| | |
|---|---|
| 📱 **Screen mirror** | See and control your phone in a Mac window. Three quality modes: **Sharp**, **Native** and **Turbo**. |
| 🔌 **Wi-Fi, wireless or USB** | Connect over Wi-Fi with the Bezel app, Wireless debugging, or a USB cable. Pair once with a QR code. |
| 📁 **Files** | Browse the phone's files from the Mac and drag and drop between the two. |
| 🖼️ **Gallery** | Look through the phone's photos on the Mac. |
| 🎥 **Webcam** | Use the front or back camera as a Mac webcam at 720p, 1080p or 4K, 30 or 60 fps. |
| ⚡ **Flick** | Open a photo or file on the phone, flick it toward the Mac, and it arrives with an animation you choose: Pop, Drop, Slide or Zoom. |
| 🖱️ **Trackpad and keyboard** | Use the phone as a Mac trackpad and a full Mac keyboard, including media, brightness and volume keys. |
| 🎛️ **Mac controls on the phone** | Play and pause, lock the Mac, and set brightness and volume. |
| 🔋 **Mac battery** | See your Mac's battery on the phone, with a learned estimate while the Mac is asleep or offline. |

## Screenshots

### Mac app

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/mac-home.png" alt="Bezel home on Mac"></td>
    <td width="50%"><img src="docs/screenshots/mac-mirror.png" alt="Screen mirror options"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Home</b>: one place for everything</sub></td>
    <td align="center"><sub><b>Screen mirror</b>: Wireless debugging, Wi-Fi, quality modes</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/mac-webcam.png" alt="Webcam settings"></td>
    <td><img src="docs/screenshots/mac-flick.png" alt="Flick settings"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Webcam</b>: front or back camera, up to 4K at 60 fps</sub></td>
    <td align="center"><sub><b>Flick</b>: choose how files arrive</sub></td>
  </tr>
</table>

<img src="docs/screenshots/mac-trackpad.png" alt="Trackpad and keyboard settings on Mac" width="60%">

<sub><b>Trackpad &amp; Keyboard</b>: let your phone control your Mac</sub>

### Android app

<img src="docs/screenshots/phone-app.png" alt="Bezel Android app: home, menu, touchpad and keyboard" width="100%">

### Big keyboard and touchpad

Turn the phone sideways to get a full keyboard and a touchpad together.

<img src="docs/screenshots/phone-keyboard-touchpad.png" alt="Landscape keyboard and touchpad" width="80%">

## Install

You need the Mac app and the Android app. Download both from the [latest release](https://github.com/shadow011-dev/bezel-app/releases/latest).

**1. Mac**
1. Download `Bezel-mac.zip` and unzip it.
2. Drag **Bezel.app** into your `Applications` folder.
3. The first time, right-click the app and choose **Open**.
   If macOS still refuses, run this in Terminal once:
   ```bash
   xattr -cr /Applications/Bezel.app
   ```

**2. Android**
1. Download `Bezel-android.apk` on your phone.
2. Open it and allow **Install unknown apps** if Android asks.

**3. Connect**
1. On the Mac, open Bezel and go to **Phone connection**. A QR code appears.
2. On the phone, open Bezel, tap the menu, then **Scan to pair**, and scan the code.
3. For the smoothest mirroring, turn on **Developer options → Wireless debugging** (or plug in a USB cable with USB debugging on).
4. Open **Screen mirror** on the Mac and press **Open**.

**Permissions**
- Trackpad and keyboard control needs **Accessibility** access on the Mac (System Settings → Privacy & Security → Accessibility).
- The webcam needs the Bezel camera driver. Use **Install or repair the Bezel Camera** on the Webcam page.
- The Android app asks for permissions like camera and file access. Allow them only on a phone you own.

## Notes

- Bezel is not signed by Apple, so macOS shows an "unidentified developer" warning the first time. This is expected.
- Keep your Mac and phone on the same Wi-Fi network for wireless connections.
- The source code is private.

---

<div align="center"><sub>Made by <a href="https://github.com/shadow011-dev">@shadow011-dev</a></sub></div>
