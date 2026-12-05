# CodeRick Studio for Linux

**English** · [Русский](README.ru.md) · [Main page](https://github.com/Phxc2v/CodeRick-Studio)

**Current version: 1.2.3.5** (2026-12-05) — Linux x64.

Add-ons such as Chroma key, Voice-over, Clean sound, Text from picture, Download video, FTP and Mail are installed from the Store inside the program.

## What to download

| File | What it is |
|---|---|
| [`coderick-studio_1.2.3.5_amd64.deb`](https://github.com/Phxc2v/CodeRick-Studio/releases/download/v1.2.3.5/coderick-studio_1.2.3.5_amd64.deb) | **Package for Ubuntu 24.04 / Debian 12+ — recommended.** ~190 MB, installs every library it needs. |
| [`CodeRickStudio-1.2.3.5-linux-x64.tar.gz`](https://github.com/Phxc2v/CodeRick-Studio/releases/download/v1.2.3.5/CodeRickStudio-1.2.3.5-linux-x64.tar.gz) | Archive for any Linux — unpack and run, nothing is installed. ~190 MB. |

All files and release notes: [v1.2.3.5](https://github.com/Phxc2v/CodeRick-Studio/releases/tag/v1.2.3.5).
The files starting with `linux-x64-` are used by the program for its updates — there is no need to download them.

## Package (.deb)

```bash
sudo apt install ./coderick-studio_1.2.3.5_amd64.deb
```

Start it from the applications menu or with `coderick-studio`. The program is placed in `/opt/coderick-studio`.
Remove: `sudo apt remove coderick-studio` (your works and settings stay). A copy installed from the package is updated
with a new package.

## Archive (.tar.gz)

```bash
tar -xzf CodeRickStudio-1.2.3.5-linux-x64.tar.gz
cd CodeRickStudio-1.2.3.5-linux-x64
./CodeRickStudio
```

- `./install-desktop-entry.sh` adds the program to the applications menu.
- Unpacked with a file manager and it says "Permission denied":
  `chmod +x CodeRickStudio app/CodeRickStudio.Worker app/createdump ffmpeg/bin/ffmpeg ffmpeg/bin/ffprobe`
- Libraries for the archive (almost all are already there on Ubuntu):

```bash
sudo apt install libicu74 libssl3t64 libfontconfig1 libasound2t64 libjack-jackd2-0 libx11-6 libxcursor1 \
  libxext6 libxfixes3 libxi6 libxrandr2 libice6 libsm6 libgl1 xdg-utils fonts-noto-cjk
```

- For pictures in the clipboard and for screen and game recording:
  `sudo apt install wl-clipboard xclip pulseaudio-utils gstreamer1.0-pipewire gstreamer1.0-plugins-base`

## Check the download

```bash
sha256sum coderick-studio_1.2.3.5_amd64.deb
# 5094a599af0b129a431c1856207c014ca4b6c2dc50db980b3bb80cec689d28d5

sha256sum CodeRickStudio-1.2.3.5-linux-x64.tar.gz
# 446a1ef9adcf9d0bc64fa1ad1f4ccb96a4f7ee53074e516e709a79e4d127a79c
```

## Requirements

- Linux x64: Ubuntu 22.04 or newer, or another Linux with glibc 2.35+; X11 or Wayland.
- The tray icon: KDE, Xfce, Ubuntu — yes; plain GNOME — with the AppIndicator extension.
- Screenshots, screen recording and game recording work on X11 and Wayland (on Wayland the system's own window picks
  the screen and the region).
- Speech recognition and translation run on the processor; in "Game recording" the sound of a single game and the
  badge over the game are not available on Linux.

## Where the app keeps its data

- Settings and logs: `~/.local/share/CodeRickStudio` (logs in `logs`).
- Your works: one works folder you choose at the first start (changed in *Settings → Works folder*).
