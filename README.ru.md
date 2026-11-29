# CodeRick Studio для Windows

[English](README.md) · **Русский** · [Главная страница](https://github.com/Phxc2v/CodeRick-Studio/blob/main/README.ru.md)

**Версия сейчас: 0.1.13** (2026-11-26) — Windows 10 / 11, 64-бит.

## Что скачать

| Файл | Что это |
|---|---|
| [`CodeRickStudio-0.1.13-setup.exe`](https://github.com/Phxc2v/CodeRick-Studio/releases/download/v0.1.13/CodeRickStudio-0.1.13-setup.exe) | **Установщик — рекомендуется.** ~93 МБ, ffmpeg внутри. |
| [`CodeRickStudio-0.1.13-setup.exe.sha256`](https://github.com/Phxc2v/CodeRick-Studio/releases/download/v0.1.13/CodeRickStudio-0.1.13-setup.exe.sha256) | Контрольная сумма SHA-256 установщика. |
| [`CodeRickStudio-0.1.13-win-x64-portable.zip`](https://github.com/Phxc2v/CodeRick-Studio/releases/download/v0.1.13/CodeRickStudio-0.1.13-win-x64-portable.zip) | Переносная версия — распаковать и запустить, ничего не устанавливается. ~70 МБ. |
| [`CodeRickStudio-0.1.13-win-x64-portable.zip.sig`](https://github.com/Phxc2v/CodeRick-Studio/releases/download/v0.1.13/CodeRickStudio-0.1.13-win-x64-portable.zip.sig) | Файл подписи переносной версии. |

Все файлы и описание выпуска: [v0.1.13](https://github.com/Phxc2v/CodeRick-Studio/releases/tag/v0.1.13).

## Установка

1. Запустите `CodeRickStudio-0.1.13-setup.exe`.
2. Если Windows покажет *«Система Windows защитила ваш компьютер»* (установщик не подписан цифровой подписью), нажмите
   **Подробнее → Выполнить в любом случае**.
3. Программа ставится в папку пользователя **без прав администратора**, ярлык появляется в меню «Пуск» (ярлык на
   рабочем столе — по желанию).
4. При первом запуске выберите язык интерфейса и папку для ваших работ.

Удалить программу: Windows *Параметры → Приложения → CodeRick Studio → Удалить*. Папка с вашими работами не удаляется.

## Переносная версия

Распакуйте zip в любую папку и запустите `CodeRickStudio.exe`. Папки `app`, `lang` и `help` должны лежать рядом с ним.
При первом запуске переносная версия сама скачает ffmpeg (архив сверяется по контрольной сумме перед распаковкой).

## Проверить скачанный файл

```powershell
Get-FileHash .\CodeRickStudio-0.1.13-setup.exe -Algorithm SHA256
# 72d2e80eab49f67a6a4c03fbdcb4851739861bfafd9e2c1de25f3c5d1d6d23c6

Get-FileHash .\CodeRickStudio-0.1.13-win-x64-portable.zip -Algorithm SHA256
# 69d66234960a447a97638ebe51b2487c5aec15d407f703036f4d9abc0b292429
```

## Требования

- Windows 10 (версия 1809 или новее) или Windows 11, 64-бит (x64).
- Видеокарта не обязательна; если она есть (NVIDIA, Intel или AMD, отдельная или встроенная), видео кодируется на ней
  быстрее.
- Интернет нужен только для обновлений и разовой загрузки моделей распознавания речи (около 420 МБ) и перевода.

## Обновления

Установленная программа сама сообщает о новой версии и ставит её только по нажатию (*Настройки → Обновления*, ветки
«Релиз» и «Бета»). Там же любое обновление можно откатить: «Вернуться на версию…».

## Где программа хранит данные

- Настройки, журналы, скачанные модели: `%LOCALAPPDATA%\CodeRickStudio` (переносится на другой диск в окне
  *Данные и место на диске*).
- Ваши работы: одна папка работ, по умолчанию `C:\Users\<вы>\CodeRick Studio` (меняется в *Настройки → Папка работ*).
