# CodeRick Studio для Linux

[English](README.md) · **Русский** · [Главная страница](https://github.com/Phxc2v/CodeRick-Studio/blob/main/README.ru.md)

**Версия сейчас: 1.2.3.5** (2026-12-05) — Linux x64.

Дополнения — Хромакей, Озвучка, Чистый звук, Текст с картинки, Скачать видео, FTP, Почта и другие — ставятся из Магазина внутри программы.

## Что скачать

| Файл | Что это |
|---|---|
| [`coderick-studio_1.2.3.5_amd64.deb`](https://github.com/Phxc2v/CodeRick-Studio/releases/download/v1.2.3.5/coderick-studio_1.2.3.5_amd64.deb) | **Пакет для Ubuntu 24.04 / Debian 12+ — рекомендуется.** ~190 МБ, сам ставит все нужные библиотеки. |
| [`CodeRickStudio-1.2.3.5-linux-x64.tar.gz`](https://github.com/Phxc2v/CodeRick-Studio/releases/download/v1.2.3.5/CodeRickStudio-1.2.3.5-linux-x64.tar.gz) | Архив для любого Linux — распаковать и запустить, ничего не устанавливается. ~190 МБ. |

Все файлы и описание выпуска: [v1.2.3.5](https://github.com/Phxc2v/CodeRick-Studio/releases/tag/v1.2.3.5).
Файлы, начинающиеся с `linux-x64-`, программа берёт для своих обновлений — скачивать их не нужно.

## Пакет (.deb)

```bash
sudo apt install ./coderick-studio_1.2.3.5_amd64.deb
```

Запуск — из меню приложений или командой `coderick-studio`. Программа ставится в `/opt/coderick-studio`.
Удалить: `sudo apt remove coderick-studio` (ваши работы и настройки остаются). Программа, поставленная пакетом,
обновляется новым пакетом.

## Архив (.tar.gz)

```bash
tar -xzf CodeRickStudio-1.2.3.5-linux-x64.tar.gz
cd CodeRickStudio-1.2.3.5-linux-x64
./CodeRickStudio
```

- `./install-desktop-entry.sh` добавит программу в меню приложений.
- Распаковали файловым менеджером, и запуск пишет «Permission denied»:
  `chmod +x CodeRickStudio app/CodeRickStudio.Worker app/createdump ffmpeg/bin/ffmpeg ffmpeg/bin/ffprobe`
- Библиотеки для архива (на Ubuntu почти все уже стоят):

```bash
sudo apt install libicu74 libssl3t64 libfontconfig1 libasound2t64 libjack-jackd2-0 libx11-6 libxcursor1 \
  libxext6 libxfixes3 libxi6 libxrandr2 libice6 libsm6 libgl1 xdg-utils fonts-noto-cjk
```

- Для картинок в буфере обмена, записи экрана и игры:
  `sudo apt install wl-clipboard xclip pulseaudio-utils gstreamer1.0-pipewire gstreamer1.0-plugins-base`

## Проверить скачанный файл

```bash
sha256sum coderick-studio_1.2.3.5_amd64.deb
# 5094a599af0b129a431c1856207c014ca4b6c2dc50db980b3bb80cec689d28d5

sha256sum CodeRickStudio-1.2.3.5-linux-x64.tar.gz
# 446a1ef9adcf9d0bc64fa1ad1f4ccb96a4f7ee53074e516e709a79e4d127a79c
```

## Требования

- Linux x64: Ubuntu 22.04 или новее, либо другой Linux с glibc 2.35+; X11 или Wayland.
- Значок в трее: KDE, Xfce, Ubuntu — есть; чистый GNOME — с расширением AppIndicator.
- Скриншоты, запись экрана и запись игры работают в X11 и Wayland (в Wayland экран и область выбираются в окне
  системы).
- Распознавание речи и перевод идут на процессоре; в «Записи игры» звук одной игры и значок поверх игры в Linux
  недоступны.

## Где программа хранит данные

- Настройки и журналы: `~/.local/share/CodeRickStudio` (журналы — в `logs`).
- Ваши работы: одна папка работ, которую вы выбираете при первом запуске (меняется в *Настройки → Папка работ*).
