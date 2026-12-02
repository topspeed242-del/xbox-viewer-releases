# Xbox Viewer for Windows

Play your Xbox on your PC, two ways:

- **Capture Card**: the Xbox's HDMI picture through a USB capture card, with the lowest lag, upscaled to your screen, with optional frame generation.
- **Remote Play**: your Xbox streamed over your home network from Xbox.com, inside the app.

This repository holds the installers and updates only.

## Install

1. Download **XboxViewerApp-win-Setup.exe** from the [latest release](https://github.com/topspeed242-del/xbox-viewer-releases/releases/latest) and run it.
2. Windows may show "Windows protected your PC" because the app isn't code-signed yet: choose **More info › Run anyway**.
3. The app installs for your Windows user only (no administrator needed), adds a Start menu shortcut and updates itself from this page: it looks for a new version when it opens and every 30 minutes, downloads it in the background, and installs it when you close the app, or at once with the **Update** button on the start screen.

Prefer no installer? Download **XboxViewerApp-win-Portable.zip**, unzip it anywhere and run `Xbox Viewer.exe`.

Needs Windows 10 or 11 (64-bit) and a DirectX 11 graphics card. Remote Play uses Microsoft Edge WebView2, which comes with Windows 11.

## First start

- The app finds your Xbox on the home network by itself when the Xbox is on. Until then, Remote Play opens Xbox.com's Remote Play page, where you sign in and pick your console.
- On the Xbox: Settings › Devices & connections › Remote features on, and Power mode set to Sleep, so the app can see it and wake it.
- For a capture card: set the Xbox to 1080p, 60 Hz, HDR off (most cards can't capture 4K or HDR).

## What it does

| | |
|---|---|
| Capture Card | 1080p at 60 fps with full 4:2:2 colour, game sound, lowest-lag display (G-Sync friendly) or no tearing |
| Upscaling | FSR 1, bicubic or bilinear to your screen; NVIDIA RTX Video Super Resolution when it's on in the NVIDIA app |
| Frame generation | 2× or 4× in-between frames. Spots 30 fps games (sent twice at 60 Hz) and fills their real gap: 30 → 120 fps on a 120 Hz screen |
| Picture | Sharpening, edge smoothing, brightness, contrast, saturation, black level, picture fit, output resolution |
| Remote Play | Xbox.com Remote Play in the app, with Better xCloud; the sign-in is kept. New and optional (Settings › Remote Play, or Ctrl+G): the stream's video through the same upscaling and frame generation as Capture Card |
| Start screen | Status of the Xbox and the card, controller and battery, wake the Xbox |
| Settings | Every option and every shortcut (Ctrl+, anywhere, or S in Capture Card), plus open the app's folder, check for updates, reset |
| Capture cards | Finds a known card by name, else any video device that isn't a PC camera; pick another in Settings › Capture Card. Reconnects when the card is plugged back in |

## Shortcuts

Ctrl+0 home · Ctrl+1 Remote Play · Ctrl+2 Capture Card · F11 full screen · Ctrl+, settings.
In Capture Card: G frame generation · U upscaling · O output size · I info bar · H all shortcuts.

## Notes

- Xbox Viewer is not made by, endorsed by or affiliated with Microsoft. Xbox is a trademark of Microsoft.
- Third-party software and licences: `THIRD-PARTY-NOTICES.txt` in the app's folder.
- The app writes a small log and its settings to `%LOCALAPPDATA%\XboxViewer` (Settings › Start › Open the app's folder). It collects no usage data. It talks only to Xbox.com (Remote Play), to this page (update check), and, through Better xCloud inside Remote Play, to GitHub for Better xCloud's own update check (turn Better xCloud off in Settings › Remote Play to avoid that).

This repository holds only the release files. The source code is kept elsewhere.

Copyright (c) 2026 topspeed242-del. All rights reserved; see [LICENSE](LICENSE).
