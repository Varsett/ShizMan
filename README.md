# ShizMan

![ShizMan main screen](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/01_main_connected.png)

**ShizMan** installs games on a Meta Quest or Android headset without a computer.

It works with multi-volume archives, APK files, split APKs and game folders, prepares the game, installs it and keeps the whole process under control. **ShizGram** is built in for downloading game archives directly from Telegram channels, **ShizPhone** sends games from an Android phone over Wi-Fi, and the built-in catalog manages Android apps for the headset.

## Components

- **ShizMan** — the main app: connection and setup, archive checks, installation queue, file manager, installed games, backups, app catalog, monitoring, storage, phone receiving and settings.
- **ShizGram** — the built-in Telegram download panel. It finds game archives in channels, downloads them and passes them to ShizMan for installation.
- **ShizPhone** — the Android phone app that sends games to the headset over Wi-Fi.  
  GitHub: [Varsett/ShizPhone](https://github.com/Varsett/ShizPhone)

## Main features

### Installation and archives

- Install games from multi-volume archives (`.zip`, `.7z`, `.rar`, `.zip.001`, `.7z.001`, `.part1.rar`), APK files, split APKs (`.apks`, `.xapk`, `.apkm`) and game folders.
- Choose files from the headset storage, a USB drive or an SMB network folder on a Windows PC.
- Quick archive check: finds missing volumes, wrong names, wrong sizes and broken numbering.
- Full archive check: reads the archive and verifies its contents when a deeper check is needed.
- Install one game or a whole queue of games, with the current game highlighted.
- Skip only the current game or cancel the entire installation.
- Automatically confirm reinstallation while keeping game data.
- Optionally delete downloaded source archives after a successful installation.
- Keep the screen awake during long installations.
- Detailed progress, remaining time and a colour-coded log; optional full real-time log and action log.

### ShizGram

- Sign in to Telegram by phone number, code and 2FA password, or by QR code. The session is remembered.
- Choose channels, mark favorites, add a public channel by link and refresh the channel list.
- Scan a channel or scan without a limit; comments can be scanned too.
- The saved channel list is shown immediately when ShizGram opens, without waiting for a new scan.
- The **Cache** window shows what is stored for the channel and lets you clear it.
- Search across all categories at once (found cards show a category badge), category filters, sorting and a “selected only” mode.
- Archive cards with cover, trailer, description, game information, favorite star and game linking.
- Select a whole archive or individual parts.
- Download selected archives or all favorites, with a download queue, per-file progress, speed, ETA, pause, resume and cancel.
- Economy mode: unpack, delete the downloaded archive and install the game to save space; optional warning and “always economy” mode.
- Free-space check before download and optional blocking when space is insufficient.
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
- Browse SMB network folders and download files or whole folders into the current pane.
- Long operations run in a queue with a progress card and Cancel button.
- Files and folders can be added to the install queue directly from the manager.
- Colour file names, row density, file palette and a separate-window mode are configurable.

### Installed games and protection

- Separate **Games** (VR) and **Apps** (2D) tabs.
- Grid/tile and list views, search by game name or package, launch any installed game.
- A Back button returns to ShizMan; the newly installed game can be highlighted automatically.
- Mark games as protected with ☕ and manage them in the **Protected games** list.
- Protection modes while a marked game is in the foreground: keep the headset awake, memory guard (soft, hard or maximum) and a temporary global cached-process limit.
- The **Games status** window shows installed games with versions and update information on VR / 2D / Sys tabs.

### Game backups

- Create backups of game data: private `data/data` and `Android/data`; optionally include APK and OBB.
- Backups are grouped by game: the latest copy is on the card, older copies open under a spoiler.
- Restore with the correct order, extract `data.ab` to files, or delete old copies.
- Choose how many copies to keep per game or keep all of them.
- Schedule automatic backups at 15/30-minute, 1/2/6/12/24-hour, 3-day or 7-day intervals — also in the background while ShizMan is closed — for all installed games or only selected games.
- Save the backup folder to a USB drive, an SMB network folder or a PC.
- Protect a backup with a password and view encrypted and protected copies safely.
- **Full backup** creates one password-protected `*.shizbackup` file with ShizMan settings, ShizGram settings, the Telegram account, catalog lists and sources, SMB connections and other app data; restore it after a factory reset or on a new headset.
- **Export/Import settings** saves or restores a smaller partial settings file.

### App catalog

- Shared categories, private/public/individual lists, search and several view modes.
- Built-in private “Quas” list with Android apps from the Quas collection.
- Add apps by direct link, latest GitHub release, APK page or Meta Store page; test access before saving.
- Install selected apps through the ShizMan queue; downloaded APKs go to `Download/ShizMan/Catalog`.
- Add list subscriptions and GitHub or cloud list sources; find, preview and import lists.
- Import and export `*.shizlist.json` lists, optionally password-protected as `*.shizlist.enc`.
- GitHub synchronization and publishing tools for repository owners.

### Monitoring, storage and diagnostics

- Live memory, storage and battery monitor in the header.
- Low-battery warnings with a configurable limit and optional background checks every 15 minutes.
- Full-screen monitoring window: profiles, profile editor, background CSV recording, session journal and camera diagnostics.
- **Storage** window: used/total/free summary, categories, folder navigation, search, sorting, view toggle, media preview and **Smart cleanup** with a safe confirmation.
- **Launch tracer**: trace an app launch, collect logs and get a verdict report that can be copied, saved or sent.
- Action log and optional real-time log.
- Statistics, feedback and headset information windows.

## Quick start

1. Install ShizMan on the headset and grant access to files.
2. Connect the headset once in “Connection setup”, or use the Connection wizard in the “Where to start” card.
3. Choose how to install a game:
   - from a file: “Install games” → “Choose file” → “Install game”;
   - from Telegram: open ShizGram, sign in, choose a channel, scan it, select an archive and press “Download selected”;
   - from a PC: choose “Network” in the file picker and pick an SMB folder.
4. If auto-install is enabled, a finished ShizGram archive is added to the queue and installed automatically.
5. To send games from a phone, install **ShizPhone**, pair it once and send files over Wi-Fi.

## Folders

| Folder | Contents |
|---|---|
| `Download/ShizMan/<archive>` | Downloaded archives and APKs ready for installation. |
| `Download/ShizMan/Other` | Downloaded text, media, documents and other non-installable files. |
| `Download/ShizManInbox` | Files received from the phone. |
| `Download/ShizManBackups/<package>/<date>/` | Game-data backups. |
| `Download/ShizManBackups/ShizMan-full-<date>.shizbackup` | Full password-protected backup of ShizMan data. |
| `Download/ShizMan-settings.json` | Partial export of ShizMan and ShizGram settings. |
| `Download/ShizManCatalog` | Exported catalog lists `*.shizlist.json` and `*.shizlist.enc`. |
| `Download/ShizMan/Monitoring` | Background monitoring CSV recordings. |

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
