# CodeRick Studio for Windows

**English** · [Русский](README.ru.md) · [Main page](https://github.com/Phxc2v/CodeRick-Studio)

**Current version: 1.2.2.7** (2026-12-03) — Windows 10 / 11, 64-bit.

Add-ons such as Chroma key, Voice-over, Clean sound, Text from picture, Download video, FTP and Mail are installed from the Store inside the program.

## What to download

| File | What it is |
|---|---|
| [`CodeRickStudio-1.2.2.7-setup.exe`](https://github.com/Phxc2v/CodeRick-Studio/releases/download/v1.2.2.7/CodeRickStudio-1.2.2.7-setup.exe) | **Setup — recommended.** ~146 MB, ffmpeg inside. |
| [`CodeRickStudio-1.2.2.7-setup.exe.sha256`](https://github.com/Phxc2v/CodeRick-Studio/releases/download/v1.2.2.7/CodeRickStudio-1.2.2.7-setup.exe.sha256) | SHA-256 checksum of the setup. |
| [`CodeRickStudio-1.2.2.7-win-x64-portable.zip`](https://github.com/Phxc2v/CodeRick-Studio/releases/download/v1.2.2.7/CodeRickStudio-1.2.2.7-win-x64-portable.zip) | Portable copy — unpack and run, nothing is installed. ~120 MB. |
| [`CodeRickStudio-1.2.2.7-win-x64-portable.zip.sig`](https://github.com/Phxc2v/CodeRick-Studio/releases/download/v1.2.2.7/CodeRickStudio-1.2.2.7-win-x64-portable.zip.sig) | Signature file of the portable zip. |

All files and release notes: [v1.2.2.7](https://github.com/Phxc2v/CodeRick-Studio/releases/tag/v1.2.2.7).
The other files of the release (`chunked-latest.json`, `manifest.json`, `files.bin` and others) are used by the
program for its updates — there is no need to download them.

## Install

1. Run `CodeRickStudio-1.2.2.7-setup.exe`.
2. If Windows shows *"Windows protected your PC"* (the setup is not code-signed), click **More info → Run anyway**.
3. Choose the functions you need: "All functions", "Video only", "Screen recording and screenshots", "Sound only" or
   your own choice. You can change it later in *Plugins → "Add or remove functions…"*.
4. The app installs into your user folder **without administrator rights** and adds a Start menu shortcut
   (a desktop shortcut is optional).
5. On first start choose the interface language and the folder for your works.

To remove the app: Windows *Settings → Apps → CodeRick Studio → Uninstall*. Your works folder is not deleted.

## Portable copy

Unpack the zip into any folder and start `CodeRickStudio.exe`. Keep the `app`, `lang` and `help` folders next to it.
At the first start the window "What do you need?" asks which functions to set up; what they need (ffmpeg, for example)
is downloaded and checked by its checksum.

## Check the download

```powershell
Get-FileHash .\CodeRickStudio-1.2.2.7-setup.exe -Algorithm SHA256
# 36d789839ec684b1b9bfdc25640306ec33e3fefeec349cfd6fc8d128eeb94285

Get-FileHash .\CodeRickStudio-1.2.2.7-win-x64-portable.zip -Algorithm SHA256
# 35f4e15fbd99d31aca7b00908c640776684535b56d4457c4a57e9ceb239836a4
```

## Requirements

- Windows 10 (version 1809 or newer) or Windows 11, 64-bit (x64).
- A video card is not required; if there is one (NVIDIA, Intel or AMD, dedicated or integrated), video is encoded on it
  faster.
- The internet is needed only for updates, add-ons from the Store and models you choose to download.

## Updates

The installed app tells you about a new version by itself and installs it only when you click
(*Settings → Updates*, channels "Release" and "Beta"). Only the changed parts are downloaded, and every update is
checked by its signature. Any update can be rolled back there with "Go back to version…".

## Where the app keeps its data

- Settings, logs, downloaded models: `%LOCALAPPDATA%\CodeRickStudio` (can be moved to another drive in
  *Data and disk space*).
- Your works: one works folder, by default `C:\Users\<you>\CodeRick Studio` (changed in *Settings → Works folder*).
