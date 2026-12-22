# PixelPerch for Windows 10

**An unofficial Windows 10 build of [PixelPerch](https://github.com/Rover1218/PixelPerch): a Dynamic-Island-style notch and a glass dock for your desktop.**

PixelPerch is made by [Rover1218](https://github.com/Rover1218) for Windows 11 only. This project does not change what PixelPerch is. It only makes the same app install and run on Windows 10.

> **Unofficial.** This is not made, supported or approved by the PixelPerch author. Please don't report problems with this build to them. Open an issue here instead.

---

## Download

**[Download PixelPerch-Setup.exe](https://github.com/pradeepdevagonda/pixelperch-win10/releases/latest/download/PixelPerch-Setup.exe)**

Or see all versions on the [Releases page](https://github.com/pradeepdevagonda/pixelperch-win10/releases).

## What you need

- Windows 10, **version 2004 or newer** (build 19041+). Press `Win + R`, type `winver` and check.
- 64-bit Windows.

## Install

1. Download `PixelPerch-Setup.exe` and open it.
2. Windows may show **"Windows protected your PC"**, because the file is not signed with a paid certificate. Click **More info**, then **Run anyway**.
3. Click **Install**.
4. If Windows asks for permission, click **Yes**. This is only needed for notifications in the island. With **No**, everything else still works.

To open the island, rest your pointer on the top of the screen. To switch the dock on, go to **Settings → Taskbar**. It is off at first.

To remove it, go to **Settings → Apps** and uninstall PixelPerch.

## Differences from the Windows 11 version

| | Windows 11 (original) | Windows 10 (this build) |
|---|---|---|
| Glass blur behind the island and dock | Yes | No, a plain tinted background is used |
| Fonts and icons | Segoe UI Variable, Segoe Fluent Icons | Segoe UI, Segoe MDL2 Assets |
| Start menu | Centered | Windows 10's own Start menu, which always opens on the left |

Some features, especially the dock and the taskbar, were designed for Windows 11 and may not work perfectly. If something looks wrong, please [open an issue](../../issues) and say your Windows version.

## Updates

**Do not install updates offered inside the app.** They come from the original project and would replace this build with the Windows 11 only version. To update, download the newest file from the [Releases page](https://github.com/pradeepdevagonda/pixelperch-win10/releases).

## Is it safe?

- The code is the original PixelPerch code with five small edits. Everything is public.
- The file is built automatically by GitHub from [the workflow in this repository](.github/workflows/build-win10.yml). You can read the steps, or run the build yourself.
- The setup is not signed with a paid certificate, which is why Windows shows a warning.
- The app adds a small certificate to Windows' "Trusted People" list so that notifications work. Uninstalling removes it.

## What this build changes

1. Lets the setup run on Windows 10 (build 19041 or newer).
2. Lets Windows accept the notification package on Windows 10.
3. Uses Segoe UI and Segoe MDL2 Assets, which Windows 10 has.
4. Uses a tinted background instead of the Windows 11 blur.

You can see the exact edits in `.github/workflows/build-win10.yml`.

## Build it yourself

1. Fork this repository.
2. Open the **Actions** tab, choose **PixelPerch for Windows 10**, and click **Run workflow**.
3. When it finishes, download **PixelPerch-Windows10** under "Artifacts".

## Credits and licence

PixelPerch is created by [Rover1218](https://github.com/Rover1218) and released under the [MIT licence](LICENSE). This project follows that licence and keeps the original copyright notice. All credit for the app belongs to the original author. If you like it, please [star the original project](https://github.com/Rover1218/PixelPerch) and use the official Windows 11 version if you can.

This build has nothing to do with Microsoft. Windows is a trademark of Microsoft.
