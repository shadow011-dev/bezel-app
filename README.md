<div align="center">

<img src="docs/screenshots/hero.png" alt="Bezel: your phone and Mac, as one" width="100%">

<br>

![macOS](https://img.shields.io/badge/Mac%20app-macOS-black?logo=apple&logoColor=white)
![Android](https://img.shields.io/badge/Phone%20app-Android-3DDC84?logo=android&logoColor=white)
![Version](https://img.shields.io/badge/version-v117-4ADE9B)

### [⬇️ Download for Mac](https://github.com/shadow011-dev/bezel-app/releases/latest/download/Bezel-mac.zip) &nbsp;·&nbsp; [⬇️ Download for Android](https://github.com/shadow011-dev/bezel-app/releases/latest/download/Bezel-android.apk)

[All releases](https://github.com/shadow011-dev/bezel-app/releases) · [What it does](#what-bezel-does) · [How Flick works](#how-flick-works) · [Screenshots](#screenshots) · [Install](#install)

</div>

<br>

<img src="docs/screenshots/product.png" alt="Bezel on a Mac showing Phone files, with the phone beside it" width="100%">

## What Bezel does

Bezel is a Mac app and an Android app that work as a pair, so your phone feels like part of your Mac. Flick a photo off your phone and it lands on your Mac. Mirror the screen, borrow the camera, and turn the phone into a trackpad.

<img src="docs/screenshots/features.png" alt="Bezel features: Flick, phone webcam, trackpad and keyboard, clipboard sync, lock and unlock, Mac controls, phone files and screen mirror" width="100%">

<sub>Flick · Phone webcam (front or back camera, up to 4K at 60 fps) · Trackpad and keyboard · Clipboard sync · Lock and unlock · Mac controls · Phone files · Screen mirror</sub>

## How Flick works

<div align="center">
  <img src="docs/screenshots/flick.webp" alt="Animation: open a photo on the phone, flick it toward the Mac, and it lands on the Mac screen" width="100%">
  <br><sub><a href="docs/screenshots/flick.mp4">Watch as a video</a></sub>
</div>

1. **Open** a photo or file on your phone.
2. **Flick** the phone toward your Mac.
3. It **lands on your Mac** with the animation you picked (Pop, Drop, Slide or Zoom).

Keep Bezel open on the Mac and the phone connected. Everything you flick is kept on the Phone files page, ready to open or save.

## A Mac battery estimate that learns

See your Mac's battery on your phone. When the Mac goes offline or to sleep, Bezel keeps estimating it from how fast it was draining, then checks that guess against the real number the next time the Mac is back.

<table>
  <tr>
    <td width="50%" valign="top"><img src="docs/screenshots/battery-online.png" alt="Mac battery card while online, with the last guess compared to the real value"></td>
    <td width="50%" valign="top"><img src="docs/screenshots/battery-offline.png" alt="Mac battery card while the Mac is offline, showing an estimate"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Online</b>: the real number, plus how close the last guess was</sub></td>
    <td align="center"><sub><b>Offline</b>: an estimate that keeps learning</sub></td>
  </tr>
</table>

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
