# CodeRick Studio for macOS

**English** · [Русский](README.ru.md) · [Main page](https://github.com/Phxc2v/CodeRick-Studio)

**Current version: 1.2.3.5** (2026-12-05) — macOS on **Apple Silicon only** (M1, M2, M3 and newer). Macs with an
Intel processor are not supported.

Add-ons such as Chroma key, Voice-over, Clean sound, Text from picture, Download video, FTP and Mail are installed from the Store inside the program.

## What to download

| File | What it is |
|---|---|
| [`CodeRickStudio-1.2.3.5-macos-arm64.zip`](https://github.com/Phxc2v/CodeRick-Studio/releases/download/v1.2.3.5/CodeRickStudio-1.2.3.5-macos-arm64.zip) | **CodeRick Studio.app** in a zip, ~141 MB, ffmpeg inside. |

All files and release notes: [v1.2.3.5](https://github.com/Phxc2v/CodeRick-Studio/releases/tag/v1.2.3.5).
The files starting with `osx-arm64-` are used by the program for its updates — there is no need to download them.

## Install

1. Unzip the file with a double-click in Finder — **CodeRick Studio.app** appears. Move it to *Applications*.
2. **The app is not signed by Apple**, so macOS does not open it with a plain double-click the first time. Once:
   **right-click the app → Open → Open**.
   - macOS 15 and newer: double-click it, then *System Settings → Privacy & Security* → at the bottom **Open Anyway**.
   - If macOS says the app is "damaged", run once in Terminal:
     `xattr -dr com.apple.quarantine "/Applications/CodeRick Studio.app"`
3. After that the app opens with a normal double-click.

## Permissions

macOS asks by itself when a function needs them:

- **Microphone** — voice recorder and voice typing.
- **Screen & System Audio Recording** — screenshots and screen recording; allow it and restart the app.
- Voice typing into other programs (hold Right Option) — the first time a window shows how to give the two
  permissions macOS asks for.
- Files on the Desktop, in Documents, Downloads, removable and network drives — macOS asks at the first access.

They can be changed later in *System Settings → Privacy & Security*. The computer sound is recorded only through a
virtual audio device such as BlackHole.

## Check the download

```bash
shasum -a 256 CodeRickStudio-1.2.3.5-macos-arm64.zip
# 30d35e7f95e188d900476e556777bca3f9df27e9283cdeb1a7a0e62a1621ea4f
```

## Good to know

- Shortcuts use ⌘ (⌘S, ⌘Z, ⌘, — settings, ⌘Q — quit); tabs — ⌃Tab.
- The close button hides the app to its menu bar icon; the Dock icon or the menu bar icon brings it back.
- Settings and logs: `~/Library/Application Support/CodeRickStudio` (logs in `logs`).
- Updates: *Settings → Updates*; only the changed parts are downloaded, every update is checked by its signature.
