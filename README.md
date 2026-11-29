# CodeRick Studio for Windows

**English** · [Русский](README.ru.md) · [Main page](https://github.com/Phxc2v/CodeRick-Studio)

**Current version: 0.1.13** (2026-11-26) — Windows 10 / 11, 64-bit.

## What to download

| File | What it is |
|---|---|
| [`CodeRickStudio-0.1.13-setup.exe`](https://github.com/Phxc2v/CodeRick-Studio/releases/download/v0.1.13/CodeRickStudio-0.1.13-setup.exe) | **Setup — recommended.** ~93 MB, ffmpeg inside. |
| [`CodeRickStudio-0.1.13-setup.exe.sha256`](https://github.com/Phxc2v/CodeRick-Studio/releases/download/v0.1.13/CodeRickStudio-0.1.13-setup.exe.sha256) | SHA-256 checksum of the setup. |
| [`CodeRickStudio-0.1.13-win-x64-portable.zip`](https://github.com/Phxc2v/CodeRick-Studio/releases/download/v0.1.13/CodeRickStudio-0.1.13-win-x64-portable.zip) | Portable copy — unpack and run, nothing is installed. ~70 MB. |
| [`CodeRickStudio-0.1.13-win-x64-portable.zip.sig`](https://github.com/Phxc2v/CodeRick-Studio/releases/download/v0.1.13/CodeRickStudio-0.1.13-win-x64-portable.zip.sig) | Signature file of the portable zip. |

All files and release notes: [v0.1.13](https://github.com/Phxc2v/CodeRick-Studio/releases/tag/v0.1.13).

## Install

1. Run `CodeRickStudio-0.1.13-setup.exe`.
2. If Windows shows *"Windows protected your PC"* (the setup is not code-signed), click **More info → Run anyway**.
3. The app installs into your user folder **without administrator rights** and adds a Start menu shortcut
   (a desktop shortcut is optional).
4. On first start choose the interface language and the folder for your works.

To remove the app: Windows *Settings → Apps → CodeRick Studio → Uninstall*. Your works folder is not deleted.

## Portable copy

Unpack the zip into any folder and start `CodeRickStudio.exe`. Keep the `app`, `lang` and `help` folders next to it.
On first start the portable copy downloads ffmpeg by itself (checked by its checksum before unpacking).

## Check the download

```powershell
Get-FileHash .\CodeRickStudio-0.1.13-setup.exe -Algorithm SHA256
# 72d2e80eab49f67a6a4c03fbdcb4851739861bfafd9e2c1de25f3c5d1d6d23c6

Get-FileHash .\CodeRickStudio-0.1.13-win-x64-portable.zip -Algorithm SHA256
# 69d66234960a447a97638ebe51b2487c5aec15d407f703036f4d9abc0b292429
```

## Requirements

- Windows 10 (version 1809 or newer) or Windows 11, 64-bit (x64).
- A video card is not required; if there is one (NVIDIA, Intel or AMD, dedicated or integrated), video is encoded on it
  faster.
- The internet is needed only for updates and a one-time download of the speech recognition (about 420 MB) and
  translation models.

## Updates

The installed app tells you about a new version by itself and installs it only when you click
(*Settings → Updates*, channels "Release" and "Beta"). Any update can be rolled back there with "Go back to version…".

## Where the app keeps its data

- Settings, logs, downloaded models: `%LOCALAPPDATA%\CodeRickStudio` (can be moved to another drive in
  *Data and disk space*).
- Your works: one works folder, by default `C:\Users\<you>\CodeRick Studio` (changed in *Settings → Works folder*).
