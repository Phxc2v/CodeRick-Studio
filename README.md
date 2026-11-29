<p align="center">
  <img src="assets/logo/coderick-studio-128.png" width="112" height="112" alt="CodeRick Studio">
</p>

<h1 align="center">CodeRick Studio</h1>

<p align="center">
  <b>Video, audio, screen, pictures, text and 3D — in one app on your own computer.</b>
</p>

<p align="center">
  <b>English</b> · <a href="README.ru.md">Русский</a>
</p>

<p align="center">
  <a href="https://github.com/Phxc2v/CodeRick-Studio/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/Phxc2v/CodeRick-Studio?label=release&color=4F8CFF"></a>
  <img alt="Windows 10 / 11 x64" src="https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-4F8CFF">
  <img alt="Languages" src="https://img.shields.io/badge/interface-English%20%7C%20Русский-6A7DFF">
</p>

<p align="center">
  <a href="https://github.com/Phxc2v/CodeRick-Studio/releases/download/v0.1.13/CodeRickStudio-0.1.13-setup.exe"><b>Download for Windows (setup, ~93 MB)</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Phxc2v/CodeRick-Studio/releases/tag/v0.1.13">All files of 0.1.13</a>
</p>

<p align="center">
  <img src="assets/screenshots/en/01-home.png" alt="CodeRick Studio — the main window" width="900">
</p>

**CodeRick Studio** is a Windows app with a set of tools for video, audio, the screen, pictures, text and 3D.
Every tool opens in its own tab in one window, and any tab can be moved out into a separate window — for example,
onto a second monitor. Everything happens **on your computer**: files are not uploaded anywhere, and a video card is
not required. If there is one (NVIDIA, Intel or AMD, dedicated or integrated), video is encoded on it faster; if that
does not work, the app carries on by itself on the processor with the same result.

One app instead of a dozen small utilities: under every finished file there is a **"Next:"** button that sends it to
the next tool — record the screen, trim it, build a video, translate the subtitles.

- **On your computer.** The internet is only needed for updates and a one-time download of the speech recognition
  and translation models.
- **Originals are never touched.** The source file is never overwritten; deleting always goes to the Windows Recycle
  Bin, after a question.
- **Full quality.** Screenshots keep every real pixel of the screen as PNG; video trimming can work without
  re-encoding.
- **Work is not lost.** Markings and projects save themselves after every action; undo (Ctrl+Z) keeps working even
  after a restart.

**Current version: 0.1.13** (2026-11-26) — [what's new](#whats-new-in-0113).

---

## Contents

- [Tools](#tools) — [Video](#video) · [Audio](#audio) · [Screen](#screen) · [Images](#images) · [Text](#text) · [3D](#3d) · [Files and comfort](#files-and-comfort)
- [Screenshots](#screenshots)
- [Download](#download)
- [Install and first start](#install-and-first-start)
- [System requirements](#system-requirements)
- [Updates](#updates)
- [Tray and hotkeys](#tray-and-hotkeys)
- [Help and feedback](#help-and-feedback)
- [Licence](#licence)

---

## Tools

### Video

| Tool | What it does |
|---|---|
| **Video editor** | Build a video from clips, photos, music and titles on tracks: titles, two video tracks, sound and music; a filmstrip and a sound "wave" on clips. Cut with the blade, move and trim clips with the mouse, snapping. Picture-in-picture moved and resized right on the preview. "Cut pauses" removes silence longer than 0.7 s in one action. Four kinds of titles. Export to MP4 with loudness levelling (−14 LUFS for social media, −16 podcasts, −23 TV and more); the project saves itself. |
| **Trim video** | Remove slips, pauses and everything extra: as many cuts as you like with the mouse on the strip, "Cut marked" / "Keep marked" always on screen. **"Fast, no re-encoding"** — seconds even for an hour-long video, quality unchanged, every audio and subtitle track kept. Automatic pause detection, rotation, aspect ratios 16:9, 9:16 (Shorts / Reels / TikTok), 1:1, volume, fades, your own music that ducks under the voice. Each piece can be saved as a separate video. |
| **GIF and frames** | A short piece of video as a GIF for a chat or a website: pick the piece on the strip of frames, see it in the player right away; width and frame rate with a hint of the file size. |
| **Audio from video** | The audio track of a video in one click: MP3, M4A (AAC), WAV, FLAC; 5.1 surround stays 5.1 in M4A. |
| **Loudness levelling** | Make all your videos equally loud: −14 LUFS (YouTube, social media), −16 (podcasts), −19 (audiobooks), −21 (music), −23 (TV, EBU R128) or your own. Measures first, then adjusts precisely; peaks no higher than −2 dBTP; video is not re-encoded. |

### Audio

| Tool | What it does |
|---|---|
| **Voice recorder** | Speak — the text appears by itself. Recording with a level meter, pause and continue; "Text as you speak"; "Who speaks" — meeting notes by person, with names you type in. Text from any recording or video. Each phrase straight to the clipboard. M4A, MP3, OGG, WAV. |
| **Speech to text** | Text from any video or recording, about 100 languages; the language is detected by itself. "Who speaks" with the time of each line, subtitles in .srt and .vtt, translation right under the text. Models download once, then everything works offline. |
| **Audio montage** | Voice, music and effects on up to 12 tracks; drag files from Explorer. Cut and move pieces with the mouse, volume with a line, fades with handles, solo and mute, undo for every step. Save as WAV (24-bit), MP3, FLAC, OGG with loudness levelling. |

### Screen

| Tool | What it does |
|---|---|
| **Screenshots** | An area (Ctrl+Alt+S) or the whole screen (Ctrl+Alt+A) from any program, even when the window is in the tray. Arrows, frames, ovals, highlighter, pencil, text, "Pixelate" for passwords and faces. Every real pixel of the screen as lossless PNG, also at Windows scaling of 125–200 %. Copied to the clipboard right away. |
| **Screen recording** | A monitor, a window or an area — with computer sound and microphone. Live preview with a red frame and sound meters, 3-2-1 countdown, pause, hotkeys. 30 or 60 fps, MP4 or MKV, "as on screen", 1080p or 720p; "Maximum (sharp text)" mode; microphone noise suppression. A finished recording goes to the video editor with one button. |

### Images

| Tool | What it does |
|---|---|
| **Photo editor** | Crop with aspect ratios, straighten, rotate, flip; exposure, shadows, temperature, sharpness, noise reduction, vignette; looks previewed on your own photo, "before \| after"; arrows, frames and text. Save as JPEG, PNG or WebP — the location is always removed. |
| **Batch processing** | Hundreds of pictures in one run: size, format, quality, rotation, new names from a pattern. The result size is visible in advance; ready presets for social media, e-mail, a website. Source files are not changed. |
| **Strip hidden data** | See in plain words what is hidden in a photo — location (GPS), camera, dates, software, author — and remove everything or only the place. No re-encoding. JPEG, PNG, WebP. |
| **Find duplicates** | Identical files and similar pictures (downsized, re-saved, renamed). The app suggests what to keep; nothing is deleted without your confirmation. |
| **QR code** | Link, text, Wi-Fi, contact, e-mail, call, SMS — in your colours, dot shape and a logo in the centre; the app checks that the code reads. PNG or SVG. Reads codes from a picture, the clipboard or the screen. |

### Text

| Tool | What it does |
|---|---|
| **Text editor** | Notes, logs and code — even multi-gigabyte files (over 50 MB open at once in read-only mode). The encoding is detected by itself (UTF-8, UTF-16, Windows-1251, KOI8-R, DOS-866 and many more). Highlighting, colour schemes, a minimap, find and replace, tabs; unsaved text is never lost. |
| **Translate** | Like a translator in the browser, only on your own computer: the translation appears as you type, 21 languages, .txt / .md / .srt / .vtt files with subtitle times kept. Ctrl+Alt+T translates copied text from any program. |

### 3D

| Tool | What it does |
|---|---|
| **3D viewer** | GLB / glTF, OBJ, FBX, STL, PLY, 3MF. Views: colour, clay, relief, transparent, wireframe, X-ray, holes in red, UV checker, "4 views at once". Checks holes, flipped faces and more — "Closed — ready to print". |
| **3D model tools** | Repair (weld vertices, close holes, fix normals), simplify without tearing the texture, convert to GLB, OBJ, STL, PLY — in one run, with an "Original / Result" comparison. |
| **Turntable video** | The model spins for a portfolio or a shop: 2–30 seconds, 720p to 4K, vertical 1080 × 1920; MP4, WebM with transparency, GIF. |
| **Prepare for 3D printing** | Real size in mm on the bed of popular printers or your own, overhangs and thin walls in colour, volume, weight and filament length for PLA, PETG, ABS; "Fix for printing", "Lay flat"; STL or 3MF. |

### Files and comfort

- **Library** — all finished files in one works folder, each tool with its own subfolder; thumbnails, search, your own
  folders, drag-and-drop, "Open in…" any suitable tool.
- **File window** — double-click any file and it opens right in the app: video and audio with a player, pictures,
  GIFs, 3D models, subtitles, texts.
- **Projects** — a switcher in the window title gathers everything made for one job into one folder.
- **Theme and zoom** — light and dark theme; interface zoom Ctrl+ / Ctrl− / Ctrl+0, a moved-out window has its own.
- **Languages** — English and Russian; a new language is added with a single file; right-to-left scripts are supported.
- **Data and disk space** — the size of the data folder and of each downloaded model, clearing caches, moving the whole
  data folder to another drive.
- **F1 help** — a page with pictures about whatever is open right now, in English and Russian.

---

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="assets/screenshots/en/02-montage.png" alt="Video editor"><br><sub><b>Video editor</b> — tracks, titles, music</sub></td>
    <td width="50%"><img src="assets/screenshots/en/15-trim.png" alt="Trim video"><br><sub><b>Trim video</b> — cut or keep the marked pieces</sub></td>
  </tr>
  <tr>
    <td><img src="assets/screenshots/en/03-audiomontage.png" alt="Audio montage"><br><sub><b>Audio montage</b> — voice, music and effects</sub></td>
    <td><img src="assets/screenshots/en/05-screenrecord.png" alt="Screen recording"><br><sub><b>Screen recording</b> — monitor, window or area</sub></td>
  </tr>
  <tr>
    <td><img src="assets/screenshots/en/06-screenshot.png" alt="Screenshots"><br><sub><b>Screenshots</b> — markup and full resolution</sub></td>
    <td><img src="assets/screenshots/en/07-photoedit.png" alt="Photo editor"><br><sub><b>Photo editor</b> — light, colour, looks</sub></td>
  </tr>
  <tr>
    <td><img src="assets/screenshots/en/14-batchimages.png" alt="Batch processing"><br><sub><b>Batch processing</b> — hundreds of pictures at once</sub></td>
    <td><img src="assets/screenshots/en/13-duplicates.png" alt="Find duplicates"><br><sub><b>Find duplicates</b> — copies and look-alikes</sub></td>
  </tr>
  <tr>
    <td><img src="assets/screenshots/en/11-qrcode.png" alt="QR code"><br><sub><b>QR code</b> — make and read</sub></td>
    <td><img src="assets/screenshots/en/16-gif.png" alt="GIF and frames"><br><sub><b>GIF and frames</b> — a piece of video as a GIF</sub></td>
  </tr>
  <tr>
    <td><img src="assets/screenshots/en/08-texteditor.png" alt="Text editor"><br><sub><b>Text editor</b> — encodings, highlighting, huge files</sub></td>
    <td><img src="assets/screenshots/en/12-viewer3d.png" alt="3D viewer"><br><sub><b>3D viewer</b> — views and model check</sub></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><img src="assets/screenshots/en/17-library.png" alt="Library" width="70%"><br><sub><b>Library</b> — all your work by folders</sub></td>
  </tr>
</table>

---

## Download

| System | Version | Files |
|---|---|---|
| **Windows 10 / 11, 64-bit** | **0.1.13** | [Setup](https://github.com/Phxc2v/CodeRick-Studio/releases/download/v0.1.13/CodeRickStudio-0.1.13-setup.exe) (recommended) · [Portable zip](https://github.com/Phxc2v/CodeRick-Studio/releases/download/v0.1.13/CodeRickStudio-0.1.13-win-x64-portable.zip) |
| Linux | — | no build in this release |
| macOS | — | no build in this release |

All files, checksums and release notes: [Releases](https://github.com/Phxc2v/CodeRick-Studio/releases).
Per-platform notes are kept in the branches [`windows`](https://github.com/Phxc2v/CodeRick-Studio/tree/windows),
[`linux`](https://github.com/Phxc2v/CodeRick-Studio/tree/linux) and
[`macos`](https://github.com/Phxc2v/CodeRick-Studio/tree/macos).

---

## Install and first start

**Setup (recommended).** Run `CodeRickStudio-0.1.13-setup.exe`. It installs into your own user folder, **without
administrator rights**, puts ffmpeg next to the program and adds a Start menu shortcut (a desktop shortcut is
optional). The app is removed in Windows *Settings → Apps*.

**Portable zip.** Unpack `CodeRickStudio-0.1.13-win-x64-portable.zip` into any folder and start `CodeRickStudio.exe`.
Keep the `app`, `lang` and `help` folders next to it. The portable copy downloads ffmpeg by itself on first start
(the archive is checked by its checksum before it is unpacked).

**Windows SmartScreen.** The setup file is not code-signed, so Windows may show *"Windows protected your PC"*. Click
**More info → Run anyway**. You can check that the file is exactly the published one by its SHA-256 (listed on the
release page and in the `.sha256` file):

```powershell
Get-FileHash .\CodeRickStudio-0.1.13-setup.exe -Algorithm SHA256
```

**First start.** The app asks for the interface language and where to keep your works (by default
`C:\Users\<you>\CodeRick Studio`; better not a OneDrive / Dropbox / Google Drive folder — every video would go to the
cloud). Speech recognition models (about 420 MB) download once in the background; translation models — when needed.

---

## System requirements

- Windows 10 (version 1809 or newer) or Windows 11, 64-bit (x64).
- A video card is not required. If there is one (NVIDIA, Intel or AMD, dedicated or integrated), video is encoded on it
  faster.
- No internet is needed to work. It is needed only for app updates and a one-time download of the speech recognition
  and translation models.
- HEIC / HEIF, AVIF, JPEG XL, TIFF and JPEG 2000 pictures open on any Windows 10 / 11 — no Microsoft Store extensions
  are needed.
- Disk space: for the app, downloaded models and your work; the works folder and the data folder can be moved to
  another drive.

---

## Updates

The app finds out about a new version by itself (a blinking badge in the title) and downloads and installs it only
when you click — no window pops up in the middle of work. Only the changed parts are downloaded, every update is
checked by its signature, and your settings and files are not touched. **Settings → Updates** has two channels:

- **Release** — tested versions (the versions published on this page);
- **Beta** — new things earlier, for those who want to try them (a bright "BETA" badge in the title).

Any update can be undone: *Settings → Updates → "Go back to version…"*.

---

## Tray and hotkeys

The app lives in the tray: closing the window hides it there, and the icon menu has captures, recording, a new note,
translation and QR code from the clipboard. Hotkeys work from any program and can be changed in Settings.

| Action | Keys |
|---|---|
| Capture area / whole screen | Ctrl+Alt+S / Ctrl+Alt+A |
| Record area / whole screen (again — stop) | Ctrl+Alt+R / Ctrl+Alt+F |
| Pause recording | Ctrl+Alt+P |
| Translate from the clipboard | Ctrl+Alt+T |
| QR code from the clipboard | Ctrl+Alt+Q |
| Help for what is open | F1 |

---

## What's new in 0.1.13

- **"Clean up video" is now part of "Trim video"** with the switch **"Fast, no re-encoding"**: the pieces are copied
  as they are and joined in seconds, with no quality loss; every sound and subtitle track stays.
- **"✂ Cut marked" / "✓ Keep marked" is always on screen** in Trim video.
- **Undo survives closing and restarting** in Trim video, the video editor, audio montage, the photo editor,
  Screenshots and the text editor.
- Deleting a marking or a project only asks — the videos, pictures and sound stay.
- Fixes: the button rows in Trim video and the video editor no longer jump; a GIF is exactly the piece selected on the
  strip.

Full release notes: [v0.1.13](https://github.com/Phxc2v/CodeRick-Studio/releases/tag/v0.1.13).

---

## Help and feedback

- **F1** anywhere in the app opens help with pictures about whatever is open.
- Found a bug or have an idea? Open an [issue](https://github.com/Phxc2v/CodeRick-Studio/issues) — in English or
  Russian.
- If something goes wrong, click **"Save logs"** (in the error window, the app menu or the tray icon menu): a small
  zip appears on your Desktop. Attach it to the issue — there are no passwords, keys, addresses or your files inside.

---

## Licence

CodeRick Studio is proprietary software, © CodeRick. All rights reserved — see [LICENSE.txt](LICENSE.txt).
This repository contains only the program's release files and documentation.

The open-source parts used by the program and their licences are listed in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) (also in the app: *About → Licences*).
