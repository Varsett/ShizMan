# ShizMan

**ShizMan** installs games on a Meta Quest or Android headset without a computer.

It works with multi-volume archives, APK files and game folders, prepares the game, installs it and keeps the whole process under control. **ShizGram** is built in for downloading game archives directly from Telegram channels, and **ShizPhone** sends games from an Android phone over Wi-Fi.

Current version: **1.5.1**.

## Components

- **ShizMan** — the main app: connection, archive checking, installation queue, file manager, installed games, phone receiving and settings.
- **ShizGram** — the built-in Telegram download panel. It finds game archives in channels, downloads them and passes them to ShizMan for installation.
- **ShizPhone** — the Android phone app that sends games to the headset over Wi-Fi.  
  GitHub: [Varsett/ShizPhone](https://github.com/Varsett/ShizPhone)

## Main features

### Installation and archives

- Install games from multi-volume archives (`.zip`, `.7z`, `.rar`, `.zip.001`, `.7z.001`, `.part1.rar`), APK files, split APKs (`.apks`, `.xapk`, `.apkm`) and game folders.
- Quick archive check: finds missing volumes, wrong names, wrong sizes and broken numbering.
- Full archive check: reads the archive and verifies its contents when a deeper check is needed.
- Install one game or a whole queue of games, with the current game highlighted.
- Skip only the current game or cancel the entire installation.
- Automatically confirm reinstallation while keeping game data.
- Keep the screen awake during long installations.
- Detailed progress, remaining time and a colour-coded log.

### ShizGram

- Sign in to Telegram by phone number, code and 2FA password, or by QR code. The session is remembered.
- Choose channels, mark favorites, add a public channel by link and refresh the channel list.
- Scan a channel or scan without a limit; comments can be scanned too.
- The saved channel list is shown immediately when ShizGram opens, without waiting for a new scan.
- The **Cache** window shows what is stored for the channel and lets you clear it.
- Search, category filters, sorting and a “selected only” mode.
- Archive cards with cover, trailer, description, game information, favorite star and game linking.
- Select a whole archive or individual parts.
- Download selected archives or all favorites.
- Download window with summary, per-file progress, current speed, pause, cancel and clear.
- Games that are actually downloading are highlighted in green; the list can be filtered to active downloads only.
- Automatic installation: when all parts are downloaded, ShizMan can queue and install the game immediately.
- Finished archives go to `Download/ShizMan`; other files go to `Download/ShizMan/Other` and open with the default app.

### Receiving from a phone

- Pair ShizPhone with the headset once using a six-digit code.
- Start receiving automatically when the screen opens, or start it manually.
- Receive APK files, archives and game folders over Wi-Fi.
- Background receiving with a permanent notification.
- Automatic stop after 30 minutes without data to save battery.
- Install a received game immediately or leave it in the queue.
- Rename broken volume names automatically and compare checksums after transfer.
- Received files are stored in `Download/ShizManInbox`.

### File manager

- Two independent panes.
- Open, copy, move, extract, rename, delete and share files.
- Extract an archive into the current or the other pane.
- Sort by name, date or size; select all; paste; go to `/sdcard`.
- Open `Android/data` and `Android/obb` through the headset connection.
- Long operations run in a queue with a progress card and Cancel button.
- Files and folders can be added to the install queue directly from the manager.
- Colour file names, row density, file palette and a separate-window mode are configurable.

### Installed games

- Grid and list views.
- Search by game name or package.
- Launch any installed game.
- A Back button returns to ShizMan.
- The newly installed game can be highlighted automatically.

### Settings

ShizMan settings are arranged in two columns with spoilers.

- **Interface** — Russian/English, ShizManager row density.
- **Phone receiving** — stop after 30 minutes without data.
- **ShizGram** — account and sign-out, ShizGram language and list density, auto-install, open the game after installation, comments scanning, category list, scan limit, external video player, “Link” for all games, cache information and clearing the message cache.
- **Display** — show all archive parts, hide completed sections, hide the start panel, queue titles only, file manager in a separate window, coloured file names, file palette, export/import settings.
- **Installation** — keep screen on, check archives before installation, auto-confirm reinstall.
- **Updates** — check for ShizMan updates automatically or manually, clear the update check cache.

## New in 1.5.1

- ShizGram integrated into ShizMan with a header button.
- Cached games appear immediately when ShizGram opens.
- Channel cache window and “Cache” button.
- Scan limit can be set to “No limit”.
- Download queue, speed display per file and overall summary.
- Active-download filter and green highlighting.
- All ShizGram settings collected in ShizMan.
- Installed games search, compact grid/list and Back button.
- Redesigned two-column settings.
- Phone receiving can start when the screen opens.
- Updated Russian and English help and user guides.

## Quick start

1. Install ShizMan on the headset and grant access to files.
2. Connect the headset once in “Connection setup”.
3. Choose how to install a game:
   - from a file: “Install games” → “Choose file” → “Install game”;
   - from Telegram: open ShizGram, sign in, choose a channel, scan it, select an archive and press “Download selected”.
4. If auto-install is enabled, a finished ShizGram archive is added to the queue and installed automatically.
5. To send games from a phone, install **ShizPhone**, pair it once and send files over Wi-Fi.

## Folders

| Folder | Contents |
|---|---|
| `Download/ShizMan/<archive>` | Downloaded archives and APKs ready for installation. |
| `Download/ShizMan/Other` | Downloaded text, media, documents and other non-installable files. |
| `Download/ShizManInbox` | Files received from the phone. |
| `Download/ShizMan-settings.json` | Exported ShizMan and ShizGram settings. |

## Important notes

- Internet is needed for Telegram downloads and update checks; local installation works without it.
- All selected ShizGram parts are placed in the download queue. The system downloads them as resources allow; seeing one active download at a time is normal.
- Completed archives in `Download/ShizMan` are not deleted when the ShizGram cache is cleared.
- Do not forget to stop phone receiving after a transfer, otherwise the headset may discharge.

## Documentation

- [Full user guide (English)](USER_GUIDE.md)
- [Полное руководство пользователя (русский)](USER_GUIDE.ru.md)

## ShizPhone

ShizPhone is the companion Android app for sending games from a phone to the headset over Wi-Fi.

- Send APK files, archives and game folders.
- Pair once with a six-digit code.
- Fix broken volume names and compare checksums after transfer.
- Install right after transfer or leave the game in the ShizMan queue.

GitHub: [https://github.com/Varsett/ShizPhone](https://github.com/Varsett/ShizPhone)

---

© Varset 2026
