# ShizMan

**ShizMan** installs games on a Meta Quest or Android headset without a computer.

It handles multi-volume archives, APK files and game folders, prepares the game, installs it and keeps the whole process under control. **ShizGram** is built in for downloading game archives directly from Telegram channels, and **ShizPhone** sends games from an Android phone over Wi-Fi.

Current version: **1.5.1**.

## Highlights

- Install games from multi-volume archives, APK files, split APKs and game folders.
- Check archives before installation and warn about missing or damaged parts.
- Install one game or a whole queue, including several games in a row.
- Automatically confirm reinstallation while keeping game data.
- See clear progress, operation status and a detailed log.
- Connect to the headset and remember the connection.
- Use the built-in two-pane file manager: open, copy, move, extract, rename, delete and share files.
- View installed games in a compact grid or list, search by name, and launch any game.
- Add files and folders to the install queue directly from the file manager.
- Receive games from a phone over Wi-Fi with the “Receive from phone” screen.
- Use the built-in **ShizGram** panel: sign in to Telegram, choose a channel, scan its files, download archives and send them to the ShizMan install queue automatically.
- Keep the headset awake during a transfer and continue after a connection loss.
- Stop receiving automatically after 30 minutes without data, so the headset can sleep and save battery.
- Work in Russian and English, with built-in help and a language setting.

## New in 1.5.1

- **ShizGram is now part of ShizMan**, with its own button in the main header.
- Cached games for the current channel are shown as soon as ShizGram opens.
- A channel can be refreshed in the background while its saved list stays visible.
- New “Cache” window shows what is stored for the channel and lets you clear it.
- Scan limit can be set to “No limit”.
- Downloads are queued automatically; all selected archive parts are kept in one queue.
- The downloads window shows current speed, per-file progress and a summary.
- “Show active” filters the game list to games that are downloading right now.
- Games that are downloading are highlighted in green.
- Download settings, account, language, cache and import/export are collected in ShizMan settings.
- Installed games screen has search, compact grid/list views and a Back button.
- Redesigned two-column ShizMan settings with spoilers.
- Phone receiving can start automatically when the screen is opened.
- Updated Russian and English help.

## Quick start

1. Install ShizMan on the headset and grant access to files.
2. Connect the headset once in “Connection setup”.
3. Install a game:
   - from a file: “Install games” → “Choose file” → “Install game”;
   - from Telegram: open ShizGram, sign in, choose a channel, scan, select an archive and press “Download selected”.
4. If auto-install is enabled in settings, ShizGram adds the finished archive to the ShizMan queue and installs it automatically.
5. To send games from a phone, install **ShizPhone**, pair it once and send files over Wi-Fi.

## Documentation

- [Full user guide (English)](USER_GUIDE.md)
- [Полное руководство пользователя (русский)](USER_GUIDE.ru.md)
- [ShizPhone](https://github.com/Varsett/ShizPhone)

## Components

- **ShizMan** — the main app: connection, installation, file manager, installed games, phone receiving and settings.
- **ShizGram** — the built-in Telegram download panel. It downloads archives and passes them to ShizMan for installation.
- **ShizPhone** — the Android phone app that sends games to the headset over Wi-Fi.

## Notes

- ShizMan works with archives such as ZIP, 7z, RAR, split volumes, APKS, XAPK and APKM.
- Internet is needed only for Telegram downloads and update checks.
- The app is designed for clear messages and predictable results, with as few manual steps as possible.

---

© Varset 2026
