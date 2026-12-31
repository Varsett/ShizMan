### ShizMan — Full User Guide

![ShizMan main screen](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/01_main_connected.png)

This guide describes every ShizMan screen, button and setting in plain language. It is intended for users, not developers.

---

#### 1. What ShizMan does

ShizMan installs games on a Meta Quest or Android headset without a computer.

It can:

- install games from multi-volume archives, APK files, split APKs and game folders, including SMB network folders and USB drives;
- check archives before installation;
- install one game or a queue of several games;
- receive games from an Android phone over Wi-Fi;
- download game archives from Telegram channels with the built-in ShizGram panel;
- manage files with a two-pane file manager, including SMB;
- show installed games and launch them;
- create, restore and store game-data backups, including full encrypted backups;
- manage Android app lists with the built-in app catalog;
- monitor memory, storage and battery, inspect storage and clean up space;
- trace app launches and keep detailed logs.

ShizMan works in Russian and English.

---

#### 2. First launch

First launch takes a little longer because the headset has to be prepared and paired once. After that, ShizMan remembers the connection and usually starts ready to install games.

##### 2.1 Before you start

Prepare the following:

- a charged headset;
- the headset and, if used, the phone on the same Wi-Fi network;
- ShizMan installed on the headset;
- access to the headset settings. You do not need a computer for the normal automatic setup;
- optionally, the **Meta Horizon** app on a phone for enabling developer mode.

It is a good idea to update the headset software before the first setup. System menus can differ slightly between Horizon OS versions.

##### 2.2 Step-by-step first launch

1. **Open ShizMan.** If the system asks for access to files, allow it. Without this permission ShizMan cannot read archives and game folders.
2. **Check the readiness strip** under the header:
   - “Access” must be green;
   - “Headset” becomes green after connection;
   - “File” becomes green when an archive, APK or folder is selected;
   - after setup and connection, the “Ready” strip appears.
3. **Open “Setup”** if the headset has never been paired. The easiest path is the **Connection wizard** in the “Where to start” card: it guides you from developer mode to a working connection, enables the screen-code service itself when possible and turns off the ADB authorization timeout. You can also choose “Automatic” → “Auto-pair” and follow the on-screen prompts. If something does not work, use the detailed scenarios in section 15.
4. **Wait for “Connected”.** When the headset is connected, the “Headset” indicator turns green and the status in the header shows “Connected”.
5. **Choose how to get the game:**
   - **from a file:** “Install games” → “Choose file”, then add more files if needed;
   - **from Telegram:** open **ShizGram**, sign in, choose a channel, scan it, select an archive and press “Download selected”.
6. **Check the install queue.** The selected files appear in the queue card. You can remove an item with its ✕ button.
7. **Install.** Press “Install game”. During installation, use “Cancel” to skip the current game or “Cancel all” to stop the queue.
8. **Optional: set up phone transfer.** Open “Receive from phone”, install ShizPhone on the phone, pair once with the six-digit code, and send games over Wi-Fi.

##### 2.3 What “ready” looks like

The main screen is ready when:

- “Access” is green;
- “Headset” is green or the header says “Connected”;
- a file is selected, or ShizGram has a downloaded archive ready to install;
- the install queue contains the game you want.

If one of the indicators is red or yellow, tap it. ShizMan opens the section where the problem can be fixed.

##### 2.4 First launch without a computer

You do not need a computer for the normal path:

1. Enable developer mode for the headset in the **Meta Horizon** phone app.
2. In the headset open **Settings → System → Developer options** and enable **Wireless debugging**. If “Developer options” is missing, tap **Build number** seven times first — see scenario 15.4.1.
3. In ShizMan open “Setup” → “Automatic” → “Auto-pair”.
4. If the system offers accessibility for reading the code from the screen, enable it. If it is unavailable, use manual pairing; accessibility is not required for it.
5. After pairing, ShizMan connects automatically.

If developer mode or wireless debugging cannot be enabled, section 15 contains alternative paths.

---

#### 3. Main screen

##### 3.1 Header

The header is always visible at the top.

On the left:

- **ShizMan**, the version number, the current-time chip (updates automatically) and “© Varset”;
- under the slogan in italics — a random phrase from the slogans list, chosen at launch;
- tap the time chip to open the full date, weekday, time, week and day of year and days until New Year, plus the timer and alarm.

On the right:

| Button | Purpose |
|---|---|
| **File manager** | Opens the two-pane file manager. |
| **Catalog** | Opens the Android app catalog. |
| **Backups** | Opens game-data backups and restore. |
| **Installed games** | Opens the list of installed games. |
| **ShizPhone Server** | Opens phone pairing and transfer. |
| **ShizGram** | Opens the Telegram download panel. The icon pulses while ShizGram is downloading. |
| **?** | Opens help. |
| **Gear** | Opens ShizMan settings. |

##### 3.2 Readiness strip

Below the header there is a strip of indicators:

| Indicator | Meaning |
|---|---|
| **Access** | ShizMan can read files. Red means access is missing. |
| **Headset** | The headset is connected. Yellow means it is not connected. |
| **File** | A file, archive or folder is selected. |
| **Ready** | Setup and connection are completed. |
| **Setup** | Opens the setup section. |
| **Connection** | Opens the connection section. |
| **Change** | Shows all completed sections again. |

Tap an indicator to open the section where the issue can be fixed.

Completed “Setup” and “Connection” sections can collapse into this strip. The behaviour is controlled by “Hide completed sections” in settings.

##### 3.3 Main sections

The main screen contains expandable sections:

1. **Connection setup** — pairing with the headset.
2. **Connection** — quick or manual reconnection.
3. **Install games** — choosing files, checking archives and installing.
4. **Log** — what ShizMan is doing.

---

#### 4. Connection setup

Open “Setup” if the headset has not been paired yet.

##### 4.1 Automatic

![Automatic setup](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/02_main_setup_auto.png)

- **Auto-pair** — ShizMan opens the pairing code window, reads the code and connects.
- **Screen code** — allows ShizMan to read the six-digit code from the screen.
- **Notification code** — reads the code from a notification when available.
- **Prepare headset** — a one-button wizard: enables developer mode, Wi-Fi debugging, removes the settings restriction, wakes the headset and checks code reading.
- **Pair again** — repeats the procedure.

##### 4.2 Manual

![Manual pairing](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/03_main_setup_manual.png)

- **Find pairing port** — searches for the port.
- **Pair with code** — connects with the port and the six-digit code.
- Enter the port and code manually if automatic search does not work.

##### 4.3 Advanced

The advanced section opens system screens:

- General settings;
- Wi-Fi debugging;
- Developer options;
- Accessibility;
- Android settings;
- screen code and notification code settings.

Use these buttons if the automatic wizard cannot complete setup.

---

#### 5. Connection

![Connection](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/04_main_connection.png)

![Connection details](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/05_main_connection_details.png)

- **Connect to headset** — finds the headset and connects.
- **Check connection** — verifies the current connection.
- **Find port** — searches for the connection port.
- **Connect to port** — connects to a port entered manually.
- **Connect via PC port 5555** — fallback when the headset is connected through a computer.

The “Connected / Not connected” status is shown in the header.

---

#### 6. Installing games

##### 6.1 Choosing files

Open **Install games**.

![File picker](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/06_file_picker.png)

- **Choose file** — choose an archive, APK, split APK or game folder.
- Supported archive names include `.zip`, `.7z`, `.rar`, `.zip.001`, `.7z.001`, `.part1.rar`, `.apks`, `.xapk` and `.apkm`.
- After the first file the button becomes **Add more**. Add other games to the queue.
- Remove all files to return to “Choose file”.
- At the bottom of the picker there are two rows of buttons: **USB** (active only when a USB drive is connected), **Network** and **Go to Download**; below — **Cancel** and **Choose folder**.
- **Network** opens the list of saved SMB connections; “New connection” creates a profile (name, address, user, password, domain, “Save password” / “Save connection”). The chosen file or folder is downloaded to `smb-import` and added to the queue. For a multi-volume archive ShizMan offers to download all volumes. If an APK is chosen and a same-named folder with OBB is next to it, it is downloaded together with the APK without questions. A file is queued only after the download completes; cancelling removes partial files. APKs from `smb-import` and `usb-import` are installed in streaming mode via `pm install-write`, without copying to `/data/local/tmp`.
- **USB** opens the mounted USB drive or the NTFS browser (read-only) and is inactive when no drive is connected.

##### 6.2 Archive checks

- **Quick archive check** — checks volumes by names, numbering and sizes. It takes seconds.
- **Full archive check** — reads the whole archive and verifies its contents. It takes longer.
- **Cancel check** — stops a running check.

##### 6.3 Queue

The queue is shown in a card below the buttons.

Each item has:

- game name and file details;
- a remove button;
- a highlighted current game during installation.

Settings can hide sizes and archive details, leaving only game names.

##### 6.4 Installation

- **Install game** — installs every game in the queue.
- During installation the button becomes **Cancel** (skip the current game) and **Cancel all** (stop the whole queue).
- After a successful installation the queue is cleared.
- If installation fails, the queue stays for another attempt.
- **Automatically confirm game reinstall** in settings skips the reinstall question; game data is kept.
- After installation only the unpacked working copy is deleted; the downloaded archive itself stays in `Download/ShizMan`. Enable **Delete source archive after installation** in settings → Installation (off by default) to remove that game's downloaded volumes after a successful install, or delete old archives manually in ShizManager.

##### 6.5 Progress and log

- The current operation, percentage and remaining time are shown above the queue.
- The log records errors, warnings and successful actions.
- **Open log** shows the full text.
- **Clear** clears the log.
- **Save** writes the log to Download.
- **Save full real-time log** in settings → Log (off by default) immediately writes a detailed `ShizmanRT-….txt` log to Download — useful if the app crashes.

---

#### 7. Installed games

Open the gamepad button in the header.

![Installed games](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/35_installed_games.png)

- The screen shows installed games and apps: the **Games** (VR) and **Apps** (2D) tabs; 2D apps and launchers are classified under Apps.
- VR apps are detected by VR/INFO launch categories, the `android.hardware.vr.headtracking` feature and Oculus/Samsung metadata; system packages and service packages `com.oculus.*`, `com.meta.*`, `com.facebook.*` are not shown in these tabs.

![Installed apps](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/36_installed_apps.png)

![Installed games list](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/49_installed_games_list.png)

![Window settings](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/50_installed_games_settings.png)

- Header buttons stay visible by default: **Tablet mode**, **Refresh**, **🗄️ Storage**, **Window settings** and the **tiles/list** toggle.
- **Tablet mode** turns the window into tiles-only mode; turning it off returns tabs, search, sorting, names, checkboxes and game buttons. The choice is remembered.
- Up to **8 game buttons** in two rows of four: **Launch**, ☕ **Game protection**, **Backup**, **Delete**, **Extract**, **Properties**, **To QGL** and **Alternative launch option**. **Window settings** choose tiles per row, the tap action and which buttons to show; in the list the game name, size and package are always shown.
- **Search** filters games by name or package.
- Tap a tile (icon) to launch a game; the **Launch** button does the same.
- **Game protection** — the ☕ button on a tile and in a list row marks a game as protected. The **“Protected games (N)”** list and all three switches — **“Keep marked games awake”**, **“Memory guard”** and **“Global cached-process limit”** — are in **Settings → “Game protection”**. While a marked game is on screen, the enabled modes work: waking the headset via ADB, watching free RAM and temporarily lowering the cached-process limit. Keeping a headset awake uses more battery, so use it on a charger when possible.
- **Back** returns to ShizMan.

If ShizMan opens this screen after an installation, the newly installed game is highlighted.

##### 7.1 Game backups

Open the backup screen with the database button in the header (to the left of the folder) or the **Backup** button on a game card.

![Game backups](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/33_backups.png)

- Each backup includes game data: private `data/data` and `Android/data`. For debuggable games private data is read through `run-as` without the system dialog; other games use `bu`.
- Backups are grouped by game: the card shows the latest backup, older ones expand under a spoiler; on the right are extract, restore and delete buttons.
- **APK** and **OBB** are added optionally with checkboxes. OBB is never taken from `adb backup`.
- Backups are stored in `Download/ShizManBackups/<package>/<date>/` with a `backup.json` description. Another folder can be chosen with the **Backup folder** button; the same folder is used for restore.
- **Save backups** copies the backup folder to a USB drive, a Windows SMB folder or shows the path and a command for copying to a PC. For USB a folder browser opens (you can create a new folder). For SMB choose a connection, then a folder on the share — you can navigate folders, create a new one with “New folder” and press “Save here”; at the share root backups go to `ShizManBackups`, in a chosen folder directly into it. SMB connections are configured in **Settings → SMB connections** and are available to all modules.
- **Export settings / Import settings** are in **Settings → Backups** (file `Download/ShizMan-settings.json`). This is a partial export: ShizMan and ShizGram settings and SMB connections, with SMB passwords in a separate encrypted block (PBKDF2-HMAC-SHA256, 600,000 iterations, AES-256-GCM); without a password only open fields are exported. Telegram, catalog lists, GitHub sync settings and source passwords are not included — use **Full backup** for those (see 7.2).
- Games without data are detected and skipped — empty backups are not created.
- Backups of games that are not installed are marked yellow and cannot be restored until the game is installed.
- ShizMan asks for confirmation before creating and before restoring. When restoring you can first save the current data.
- **Latest only** leaves one latest backup per game. **Back up all games** processes only games with data.
- The number of backups to keep per game is set in **Settings → Backups**; **Keep all** never deletes older backups.
- **Extract data** unpacks `data.ab` into the `extracted` folder for viewing.

Correct restore order:

1. Launch the game and save.
2. Close the game.
3. Restore the backup.
4. Launch the game again.

Otherwise the game may not see the restored saves. During backup and restore Android shows a system confirmation window: ShizMan confirms it itself if the accessibility service is enabled, otherwise confirm it manually.

##### 7.2 Full encrypted backup

![Full backup dialog](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/16_full_backup_dialog.png)

**Settings → Backups → Full backup** creates one encrypted file with all ShizMan data; **Restore full backup** restores it, including after a factory reset or on a new headset.

- **File**: `Download/ShizManBackups/ShizMan-full-YYYYMMDD-HHMMSS.shizbackup`. The creation window explains the contents and asks for the password twice; an empty password is not accepted, and the fields must match.
- **Contents**: ShizMan and ShizGram settings, links and favorites, the Telegram account (TDLib session files and your API keys), catalog lists and sources with `catalog.json`, GitHub sync settings, passwords of encrypted catalog lists, SMB profiles, SMB passwords and the SMB pane cache.
- **Encryption**: the whole intermediate archive is encrypted with PBKDF2-HMAC-SHA256 (600,000 iterations, random salt) and AES-256-GCM. The password is required, is never stored in the app and cannot be recovered; keep it separately.
- **Restore**: copy the `*.shizbackup` file to `Download/ShizManBackups`, open **Settings → Backups → Restore full backup**, choose the file and press **Next**, then enter the password. On a wrong password or a damaged file ShizMan shows an error and offers to try again. After decryption it shows the backup version, device, date and contents; press **Restore** to replace the current settings, catalog, secrets and Telegram session. After completion press **Reload** to recreate the window with the restored settings.

![Restore full backup dialog](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/17_restore_backup_dialog.png)

- **Telegram**: TDLib session files are stopped during copying and restarted after backup or restore. API keys and TDLib files are restored together. Android Keystore secrets are decrypted only inside the encrypted archive and re-encrypted with the new device's Keystore during restore.
- **Partial export**: **Export settings / Import settings** is a separate smaller file for settings and SMB connections only; it has no Telegram, catalog lists, GitHub sync settings or source passwords. **Full backup** always includes everything.

![Export settings dialog](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/18_export_settings_dialog.png)

- **Factory reset**: before resetting, create a full backup and copy the `*.shizbackup` file off the headset (to a PC, cloud or USB drive). After reset install ShizMan, grant file access, return the file to `Download/ShizManBackups` and choose **Restore full backup**.

---

#### 8. File manager

Open the folder button in the header.

The file manager has two independent panes.

![File manager](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/34_file_manager.png)

##### 8.1 Toolbar

| Button | Purpose |
|---|---|
| **ShizMan** | Returns to the main ShizMan window. |
| **Headset status** | Shows the headset connection and reconnects. |
| **Home** | Opens `/sdcard`. |
| **Select all** | Selects all files in the pane; press again to clear. |
| **Paste** | Pastes copied or cut files into the current folder. |
| **SMB** | Opens a Windows folder: view and download files or whole folders into the current pane. |
| **Back** | Goes to the parent folder. |
| **Menu** | Folder actions and settings. |

##### 8.2 File list

- Tap a folder to open it.
- Tap a file to open it in a suitable app.
- Long press opens the action menu.
- The checkbox to the left selects a file or folder.
- Column headers **Name**, **Date** and **Size** sort the list; tap again to reverse the order.

##### 8.3 Actions

- **Open** — open a folder or file.
- **Extract here** — extract an archive into the current pane.
- **Extract to pane** — extract into the other pane.
- **Copy to clipboard** — copy the selection.
- **Copy to pane** — copy to the other pane.
- **Cut** — move the selection.
- **Paste** — paste into the current folder.
- **Send** — share files with another app.
- **Delete** — delete the selection.
- **More…** — open in the other pane, add a tab, rename, properties, copy path, add to install queue.

Long operations are queued. A card at the bottom shows progress and a Cancel button.

##### 8.4 Display settings for the file manager

In ShizMan settings:

- **Files in a separate window** — opens the file manager as a separate panel.
- **Colour file names** — colours file names by type.
- **ShizManager row density** — compact, normal or spacious.
- **File palette** — presets and per-type colours.
- **Export settings / Import settings** — save or restore settings.

![File palette](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/29_file_palette_dialog.png)

---

#### 9. ShizGram

ShizGram is the built-in Telegram download panel. It downloads archives and sends them to ShizMan for installation.

![ShizGram](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/38_shizgram.png)

##### 9.1 Opening and signing in

- Open ShizGram with the ShizGram button in the header.
- Sign in with a phone number, Telegram code and 2FA password, or with a QR code.
- The session is remembered; you do not need to sign in every time.
- **Retry phone input** appears if the number or code was entered incorrectly.
- **Back** returns to ShizMan.

##### 9.2 Channels

- Tap the **# channel** badge to open the channel list.
- Search channels by name or username.
- Mark channels as favorites.
- “Show favorites only” limits the list to favorite channels.
- Tap a channel to select it.
- **Refresh** reloads the channel list.
- **Add by link** adds a public channel by name or link.
- When a channel is selected, ShizGram shows its saved list immediately. Press **Scan** to update it.

##### 9.3 Scanning and cache

- **Scan** reads the latest messages from the channel. The number is set in ShizMan settings → ShizGram.
- **No limit** means scanning all available documents.
- **Cache** shows how many files and archives are saved for the channel. It can show the saved list or clear it.
- Cached games appear without waiting for a scan.
- **Comments** can also be scanned if “Scan channel comments” is enabled in settings.

##### 9.4 Search, filters and categories

- **Search** filters archives and parts by name across all categories at once, regardless of the selected filter; found cards show a category badge. With an empty search, the list is filtered by the selected category.
- **Category** dropdown filters by Games, Video, Photos, Audio, Archives, Documents, Programs, Other or Favorites.
- **Sort** dropdown sorts by size, name, part count, date or duplicates.
- The arrow next to the sort list switches ascending/descending order.
- **Show category list** is a setting in ShizMan → ShizGram. It is off by default, so only the selected category is shown. Turn it on to see category headers.
- **Select all** marks all archives.
- **Selected only** shows only marked archives.

##### 9.5 Archive card

Each archive card has:

- a checkbox that selects the whole archive;
- the archive name — tap to expand or collapse its parts;
- cover, size, part count, date and category;
- for games — a normal-mode line (minimum 3×, with reserve 4× the game size; with `~`) and a blue economy-mode line (about 2×, archive deleted after unpacking), with “may not be enough…” / “not enough…” warnings (yellow/red);
- **Favorite** star;
- **Cover** button;
- **Trailer** button;
- **Description** button;
- **Info** button;
- **Link** button if the game is not identified.

When an archive is expanded, each part has its own checkbox.

##### 9.6 Downloading

- Select an archive or individual parts.
- Before downloading ShizMan checks free space. Normal mode is conservative: minimum 3×, with reserve 4× the game size; economy mode is about 2× because the downloaded archive is deleted after unpacking.
- **Download selected** starts the queue.
- **Download economically** (blue button) does the same for selected archives but in economy mode: the archive is unpacked, the downloaded archive is deleted, then the game is installed. A warning appears before starting with “Cancel” and “OK” buttons; it can be disabled with “Show economy mode warning”.
- **Download favorites** downloads all favorites from all channels.
- **Always use economy download** in settings → ShizGram makes “Download selected” and “Download favorites” use economy mode as well.
- If there is not enough space, a dialog appears with **“Download and install”**, **“Download only”** (the archive is saved to `Download/ShizMan`, not queued or installed; the archive path is shown after download) or **“Cancel”**.
- **Block downloads when space is insufficient** (Settings → ShizGram, on by default): when “Download and install” is chosen and space is tight or insufficient, a block dialog appears; it can be turned off there at your own risk. “Download only” and “Cancel” remain available.
- All selected parts are placed in the download queue. The app downloads them in the order the system allows.
- **Pause / Resume** stops and continues the queue.
- **Cancel** asks for confirmation; after confirmation it stops downloads, removes unfinished files and clears the download lists.
- **Downloads** opens the download window.

##### 9.7 Download window

The window shows:

- summary: active downloads, completed files, total size and speed;
- every file with status, size, percentage and speed;
- **Split speed between archive files** — switch at the bottom left (on by default): the archive speed is split between remaining files and the ETA is recalculated; the switch applies immediately and affects display only;
- **Clear** — clears the list; if active downloads exist, choose “Clear everything” or “Finished only”;
- **Show active / Show all** — filters the main game list to active downloads or shows everything;
- **Close**.

Games that are downloading are highlighted in green in the main list. The status “Downloading” is shown only for files that are actually receiving data.

##### 9.8 Where files are saved

- Archives and APK files: `Download/ShizMan/<archive>`.
- Other files (text, media, documents): `Download/ShizMan/Other`, then they open in the default app.
- Finished files are not deleted when the cache is cleared. To the right of the “From cache” line a yellow rectangular hint says “Economy: archive is deleted after unpacking”.
- After installation only the unpacked working copy is deleted, the archive stays. Enable **Delete source archive after installation** in settings → Installation, use economy mode, or delete old archives manually in ShizManager.

##### 9.9 Automatic installation

In ShizMan settings → ShizGram:

- **Install immediately after adding to the queue** — when an archive is fully downloaded, ShizMan queues and installs it automatically.
- **Open the game after installation** — after installation, the installed games screen opens at the new game.

If auto-install is off, the archive is added to the queue and can be installed manually.

---

#### 10. ShizPhone Server

Open the phone button in the header.

![ShizPhone Server](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/37_phone_receive.png)

##### 10.1 Pairing

- The screen shows a six-digit pairing code.
- Open **ShizPhone** on the phone.
- Press **Find headset** or enter the address manually.
- Enter the code and press **Link**.
- After pairing, the phone connects automatically.

Buttons:

- **Back** — returns to ShizMan.
- **Start receiving / Stop receiving** — starts or stops the receiver. The button is green when starting and red when stopping.
- **New code** — creates a new pairing code.
- **Forget phone** — removes the pairing; the next connection needs a new code.
- **Get ShizPhone from GitHub** — opens the phone app page.

##### 10.2 Options

- **Start receiving when this screen opens** — on by default. The receiver starts automatically when the screen opens.
- **Receive in background** — keeps receiving while the screen is off, with a permanent notification.
- **Stop receiving after 30 minutes without data** — stops the receiver to save battery.

##### 10.3 Transfers

- The screen lists paired devices and current transfers.
- Progress is shown for each file.
- Received files are stored in `Download/ShizManInbox`.
- **Install right after transfer** adds the received game to the ShizMan queue and installs it.

> Do not forget to stop receiving after the transfer. Otherwise the headset may fully discharge.

---

#### 11. Settings

Open the gear in the header. Settings are arranged in two columns with spoilers. The **🔍 Search** button in the settings header searches actions, names, descriptions and sections of switches and settings; tapping a result opens the needed section, scrolls to the item and highlights it.

![ShizMan settings](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/08_settings_top.png)

##### 11.1 Interface

- **Language** — Russian or English.
- **Row density in ShizManager** — compact, normal or spacious.
- **Icons per row in “Installed games”** — from 3 to 7; with 6–7 buttons on tiles are hidden.
- **Hide buttons in the game list** — removes “Backup”, “Delete” and “Launch” buttons from list and tile views; launching still works by tapping a row or tile. Off by default.
- **Icon pulse brightness** — brightness of the phone and ShizGram icon pulse.
- **Time and slogan in the header** — the colour time chip between the version and “© Varset” updates automatically; tap it to open the full date, weekday, time, week and day of year and days until New Year. The slogan is shown in italics and chosen randomly at launch.
- **Theme and accent** — choose a light/dark theme and accent colour; the dialog shows theme samples and an accent palette.

![Theme and accent dialog](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/09_theme_dialog.png)

##### 11.1a Timer and alarm

- **Run timer and alarm in the background** — off by default; when off, signals do not fire while ShizMan is closed, and a missed timer fires when you return to the app.
- **Signal melody** — 10 calm melodies with different timbres: “Lullaby” (harmonica), “Evening” (piano), “Morning” (flute), “Stream” (music box), “Waltz” (guitar), “Quiet Lake” (bells), “Wind” (marimba), “Stars” (synth), “House by the road” (clarinet) and “Dream” (kalimba). The melody plays immediately when selected.
- **▶ Play melody** — plays the selected melody. The signal uses the alarm stream, so it is audible even at zero notification volume.
- **Repeat signal after** — “Do not repeat” (default), 1, 5, 10, 15 minutes or a custom value.
- **Increase volume on each repeat** — off by default.
- In the clock window: **Timer** with 1/5/10/15/30/60 minute presets and custom minutes and seconds, the countdown is shown in the clock chip; **Alarm** with a list, time, repeat “once / daily / weekdays / weekends”, enabling and deleting. When triggered, a window and notification appear with a **“Stop”** button.

##### 11.2 ShizPhone Server

![Phone receiving settings](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/12_settings_receive_phone.png)

- **Stop receiving after 30 minutes without data** — saves battery when no file is being sent.

##### 11.3 ShizGram

- **Telegram account** — shows the current account.
- **Open ShizGram** — opens ShizGram for sign-in or channel selection.
- **Sign out** — red button; requires typing `ok` to confirm. The Telegram session is removed; downloaded files and the install queue stay.
- **ShizGram language** — Russian or English.
- **List density** — compact, normal or spacious.
- **Install immediately after adding to the queue** — auto-install downloaded archives.
- **Sound when download completes** — a soft melodic signal when all files are downloaded; on by default.
- **Always use economy download** — “Download selected” and “Download favorites” work like “Download economically”: the archive is deleted after unpacking, then the game is installed; off by default.
- **Show economy mode warning** — show a warning before “Download economically” that the downloaded archive will be deleted after unpacking; on by default.
- **Block downloads when space is insufficient** — when space is low, “Download and install” shows a block dialog; on by default, turn off at your own risk.
- **Open the game after installation** — open the installed games list at the new game.
- **Show screenshots button (unavailable)** — reserved option; currently disabled.
- **Scan channel comments** — search for files in comments as well.
- **Show category list** — show category headers in ShizGram; off by default.
- **How many messages to scan** — 1000, 2000, 5000, 10000, 20000 or no limit.
- **Open videos in an external player** — use the system video player.
- **Show “Link” for all games** — show the link button even for identified games.
- **Cache** — message cache size and file cache size; **Clear messages** removes the saved channel list.
- **Import/Export** — saves and restores ShizMan and ShizGram settings. A Telegram account archive is always encrypted with a password (AES-256-GCM); without a password such an export is not created.

![ShizGram cache settings](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/21_settings_shizgram_cache.png)

##### 11.4 Display

- **Show all archive parts** — show every volume in the file picker.
- **Hide completed sections** — collapse completed setup and connection sections into the “Ready” strip.
- **Hide “Where to start” panel** — hides the guide card.
- **Only game names in the queue** — hides sizes and archive details.
- **Files in a separate window** — opens the file manager as a separate panel.
- **Colour file names** — colours names by file type.
- **File palette** — presets and per-type colours.

![Display settings](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/10_settings_display.png)

##### 11.5 Installation

- **Keep screen on during installation** — prevents the headset from sleeping.
- **Check archive before installation** — quick archive validation.
- **Automatically confirm game reinstall** — skips the reinstall question; data is kept.
- **Delete source archive after installation** — after a successful install delete that game's downloaded volumes from `Download/ShizMan`; off by default.

![Installation settings](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/11_settings_installation.png)

##### 11.5a Log

- **Save full real-time log** — immediately writes a detailed `ShizmanRT-….txt` log to Download; off by default.
- **Action log** — records what was installed, cleaned and exported. In its window the **Save** button creates `Download/ShizMan-action-log-YYYYMMDD-HHMMSS.txt`.

![Log settings](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/13_settings_log.png)

![Action log dialog](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/25_action_log_dialog.png)

##### 11.5b Monitoring and battery

- **Memory and storage monitor** — shows free RAM and storage in the header in real time and warns when storage fills up. Header segments are coloured separately: storage green above 50%, red below 10%, otherwise yellow; battery green above 50%, red below 15%, otherwise yellow; RAM+Swap red when available RAM ≤10% or Swap ≥85%, green when RAM >20% and Swap <50%, otherwise yellow.
- **Warn about low battery** — shows a warning when the charge reaches the selected limit; works both on battery and while charging.
- **Low battery warning limit** — 5, 10, 15, 20, 25, 30, 40 or 50%.
- **Background battery check** — checks the charge every 15 minutes through the system JobScheduler and sends a high-priority notification even when ShizMan is closed; does not keep ShizMan in memory. Off by default.
- **Monitoring** — opens the full-screen monitoring window: vertical section bar, live values, profiles and profile editor, background CSV recording to `Download/ShizMan/Monitoring`, session journal and camera diagnostics. The **Memory** tab shows Swap used/free/total and swap in/out speeds (`pswpin`/`pswpout`), `MemFree`/`MemAvailable`, Cached/Buffers/SReclaimable, memory PSI (`some`/`full`) and LMKD events; where SELinux blocks PSI it shows “n/a (SELinux)”.
- **Monitoring journal** — opens the monitoring window directly on the session journal.

![Monitoring and battery settings](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/14_settings_monitoring_battery.png)

![Monitoring](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/39_monitoring.png)

![Monitoring profiles](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/40_monitoring_profiles.png)

![Monitoring profile editor](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/41_monitoring_editor.png)

![Monitoring journal](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/42_monitoring_journal.png)

![Camera diagnostics](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/43_monitoring_cameras.png)

##### 11.5c Game protection

The **“Game protection”** section in settings collects all protection modes for marked games in one place. Games are marked in **“Installed games”** with the ☕ button and shown in the **“Protected games (N)”** list, where you can untick or remove them. All three switches apply to marked games while they are in the foreground; if all are off or the list is empty, the foreground service does not run.

- **Keep marked games awake** — master wake switch. While a marked game is in the foreground, the foreground service periodically sends `KEYCODE_WAKEUP` via ADB, sets the game to the active standby bucket, exempts it from Doze and allows background activity.
- **Memory guard** (off by default) — while a marked game is in the foreground, checks `MemFree` via ADB and when it drops below 180 MB frees memory, recording the freed amount in the action log. Three modes (“Memory guard mode”): **Soft** (default) — `am kill-all`, cached and background processes only; **Hard** — additionally `am force-stop` background user apps (like “Deep” RAM cleanup; apps start from scratch next time); **Maximum** — additionally stops a verified list of background Oculus services and system apps (store, library panel, trust-service, permissioncontroller, socialplatform, vrusb and others), plus all running background user/2D apps such as QGO and Lightning Launcher. The threshold is the same for all three modes — 180 MB; “Maximum” differs only by harder actions. The active game, ShizMan, critical system and VR processes are not affected; `force-stop` is not used for the active game. LMK is not disabled, but the guard helps avoid reaching the 73 MB threshold. It does not replace the RAM cleanup scheduler, which cleans while the headset is idle.
- **Global cached-process limit** (off by default) — while a marked game is in the foreground, temporarily lowers the system `max_cached_processes` to 8 via `device_config` and restores the previous value after the game exits, the switch is turned off or the service stops. System-wide; behaviour may vary between firmware versions. Can be used together with “Memory guard”.
- **Scheduled auto-backup** — the same settings as in “Backups”: automatically save copies of installed game data to the chosen folder (default `Download/ShizManBackups`), interval 15/30 minutes, 1/2/6/12/24 hours, 3 or 7 days, and how many copies to keep per game. Backups are created without encryption, including in the background while ShizMan is closed: the system JobScheduler checks the schedule every 15 minutes, and while the headset is worn or a game is open, a background run is postponed until the next check. The folder and manual run remain in “Backups”. **“Auto-backup selected games only”** (off by default) and the **“Games for auto-backup (N)”** button let you back up only selected games instead of all installed games; selection is ticked in the installed games list.

##### 11.5d Backups and auto-backup

The **“Backups”** section in settings contains game backup settings:

- **How many copies to keep per game** — 1, 2, 3, 5, 10 or “Keep all”.
- **Scheduled auto-backup** — automatically save installed game data to the chosen folder (default `Download/ShizManBackups`) at 15/30-minute, 1/2/6/12/24-hour, 3-day or 7-day intervals; also runs in the background while ShizMan is closed via JobScheduler (postponed while the headset is worn or a game is open).
- **Auto-backup selected games only** and the **“Games for auto-backup (N)”** button — limit auto-backup to chosen games.
- **Open backups** — go to the backups screen (section 7.1).
- **Export settings / Import settings** — partial file `Download/ShizMan-settings.json`.
- **Full backup / Restore full backup** — encrypted `*.shizbackup` file (section 7.2).

![Backup settings](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/15_settings_backups.png)

##### 11.6 Updates

- **Check for ShizMan updates** — automatic check of GitHub Releases.
- **Check at most once a day** — off by default; when on, automatic startup check is skipped if less than 24 hours passed since the last successful check. Manual check always works.
- **Check now** — manual check.
- **Clear cache** — removes cached update information.
- **Export safety** — SMB passwords are exported only in a separate `smb_secrets_enc` block (PBKDF2-HMAC-SHA256, 600,000 iterations, AES-256-GCM); without a password only open fields are exported. A separate **Full backup** encrypts the entire archive (settings, Telegram session and API keys, catalog, GitHub sync settings, source passwords, SMB profiles and passwords) and requires a password. A ShizGram archive with the Telegram session (`td.binlog`, `db.sqlite`, API keys) is always encrypted with AES-256-GCM and is not created without a password. SMB passwords, catalog secrets and the SMB pane cache are stored encrypted on the device with an Android Keystore key and re-encrypted on restore.

![Update settings](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/23_settings_updates.png)

##### 11.7 Done, Statistics, Feedback and Information

The **Done** button is in the bottom-right corner of the settings window. The bottom-left corner has **Statistics**, **Feedback** and **Information**.

- **Information** opens a scrollable window with headset data in colour sections: “Device” (model, serial number, firmware, Horizon OS build number, environment version), “Memory” (total, used, free, usage, RAM), “Network” (IP address, Wi-Fi signal and speed), “Date and time” (date and time, time zone, time zone offset) and “Battery” (battery level and temperature, battery degradation, controller charge). Values are highlighted green, yellow or red by state. **Copy** copies sections and lines to the clipboard, **Save** writes `ShizMan-info-<date-time>.txt` to `Download` (or the app folder without all-files access).
- **Statistics** opens a window with the data to be sent: device model, firmware version (from `dumpsys package com.oculus.systemux`), ShizMan version and a unique random installation ID. Sending happens only via the **Send** button; **Cancel** closes the window. The file `shizman-stats-<ID>-<date-time>.json` is uploaded to Koofr cloud.
- **Feedback** opens a window with a text field for a review, suggestion or error report and checkboxes “Send log” and “Send real-time log” (off by default). The same unique ID, ShizMan version, device model and firmware version are sent with the text; the file is called `shizman-feedback-<ID>-<date-time>.json`. “Send log” attaches the current session log `shizman-feedback-log-<ID>-<date-time>.txt`, while “Send real-time log” finds the latest `ShizmanRT-….txt` in `Download` and attaches it as `shizman-feedback-rtlog-<ID>-<date-time>.txt`; if the file is missing, ShizMan reports it and suggests enabling “Save full real-time log” in settings → Log. The unique ID links feedback to a device but contains no serial number or account data. The “Send action log” checkbox is off by default; the action log window has a **Save** button creating `Download/ShizMan-action-log-YYYYMMDD-HHMMSS.txt`.

![Feedback dialog](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/26_feedback_dialog.png)

![Statistics dialog](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/27_statistics_dialog.png)

![Information dialog](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/28_information_dialog.png)

##### 11.8 App catalog

The **Catalog** button is in the header to the left of “Backups”. The catalog stores lists of Android apps for the headset and installs selected apps through the ShizMan queue.

![Catalog](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/30_catalog.png)

- **Categories** are shared: “VPN & proxy”, “Media”, “Utility”, “ADB utilities”. Filters at the top of the window choose visibility (all, public, private, individual), category and a specific list.
- **Catalog view**: the button on the right of the search bar cycles **cards → tiles → 2 → 3 → 4** tiles per row (`☰ → ▦ → 2 → 3 → 4`) and remembers the choice; in tile view entries have a checkbox, name, category/list, description, update tags and an action button.
- **Four built-in lists**: **Apps**, **ADB**, **VPN** and **Media** (60 entries in total). Old Quas-list installations are migrated automatically; custom list titles are kept.
- **Selecting and installing**: the checkbox on the left selects an entry; “Install” or “Install (N)” downloads the APK (direct links, latest GitHub releases, HTML page parsing) to `Download/ShizMan/Catalog` and queues it for installation in ShizMan.
- **Adding an app**: “+ Add ▾” → “Add app” opens a window with fields “App name”, “Access link”, “Type” (direct link, GitHub — latest release, APK page, Meta Store/page), “Category”, “List” and “Note”. The category and list dropdowns have “New category” and “New list” items. “Test access” checks the link without installing and shows the result.
- **Lists**: “+ Add ▾” → “Create list” creates a private, public or individual list; “To list…” copies or moves selected entries; “Manage list…” opens export, rename and delete. “Create editing copy” creates a local copy with the “(copy)” suffix, keeping the original name and source ID in metadata; old copies are migrated automatically. Deleting a source list removes it from the catalog but keeps it in the source: an encrypted one returns as 🔒 “encrypted · password required”, and its password is removed from Android Keystore; an unencrypted one is simply hidden. Delete the whole source with the “Delete” button in the sources window — that removes all its lists and all saved passwords of that repository.
- **Subscriptions and sources**: “Subscription” adds a public JSON catalog by URL; “List sources” lets you specify a GitHub repository (searching `*.shizlist.json`, `*.shizlist.enc` and `catalog.json`) or a cloud JSON catalog. After pressing **Find lists**, the **“Lists found”** window shows all found lists and entry counts; tick the ones you need and press **Add** — a password is requested only for ticked encrypted lists, and ticked lists appear in the catalog immediately. Unticked encrypted lists remain in the source as 🔒 “encrypted · password required” and ask for a password when imported. The “List sources” window has **Forget list passwords** to remove all saved list passwords from the device. “Refresh” updates subscriptions and sources manually (also once a day when opened). Encrypted list passwords are stored in Android Keystore; they are cleared when a list or source is deleted. Source and subscription cards have **Share** and **Copy address** buttons. Each source card has a **Lists** button showing all lists of the source (including still locked ones) with entry counts; tick any lists, **All** or **None** and press **Show in catalog** — ticked encrypted lists ask for a password and load. The selection is saved after refreshing the source; hidden lists remain in the source but are not shown in the catalog.
- **Import and export**: “+ Add ▾” → “Import lists” offers “URL”, “Local” or **“From connected source”** (choose a source, tick the needed or all lists and press **Import**; an encrypted list asks for a password on import). If an imported list has the same name as a list already shown in the catalog, ShizMan compares entries and offers **Replace list**, **Add missing** or **Cancel**. Import saves downloaded `*.shizlist.json`, `*.shizlist.enc` or JSON catalogs as private lists. “Export” creates an individual list from selected apps and saves `*.shizlist.json` to `Download/ShizManCatalog`; with “Protect with password” (at least 4 characters, repeated) it saves `*.shizlist.enc` encrypted with AES-256-GCM. The password is not saved; when importing an encrypted file ShizMan asks for it, and the recipient needs the password separately.
- **GitHub sync and publishing**: “List sources” → “GitHub sync” saves the repository, branch and GitHub access key in Android Keystore and uploads lists encrypted. After saving the key, the owner menu “🛠 Publish ▾” appears in the catalog header with “Replace original with copy…”, “Publish copy…”, “Sync local list…” and “Forget saved GitHub key”. For encrypted lists the publishing password is requested separately and is not saved. After deleting the key the “Publish” button hides, while source passwords remain on the device.
- **Editable copies and originals**: “Replace original with copy…” updates the original on GitHub from the edited copy, keeping the original path; “Publish copy…” writes the copy as a new or separate file. If the original path is not saved, choose “Add copy”.

![Catalog add menu](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/31_catalog_add_menu.png)

![Catalog VPN list](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/32_catalog_vpn.png)

![Catalog settings](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/22_settings_catalog.png)

##### 11.9 Service: RAM, Wi-Fi debugging, autostart and Launch tracer

The **Service** section in settings contains tools that work through a connected ADB shell without root. **Double Tap** and **Fidelity CAS** are in **Settings → Display**.

![Service settings](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/24_settings_service.png)

- **Clean RAM** — shows free and total memory and two cleanup modes. **Gentle** finishes only background and cached processes of user apps (`am kill`). **Deep** additionally stops background user apps (`am force-stop`); they start from scratch next time. System and VR processes (`com.oculus.*`, `com.meta.*`, `com.facebook.*`, `com.android.*`), persistent services, ShizMan and the active app are protected. After cleanup it shows the number of closed apps, freed and free memory. Android may restart background apps, and battery use may rise slightly.
- **Double Tap** — double-tap sensor status (`cmd sensorservice get-uid-state com.oculus.vrshell`), **Enable** and **Disable** buttons. Disabling lasts until the headset is rebooted.
- **Fidelity CAS** — sharpening filter status: `layerFilter` (4 — CAS, 3 — Meta Quest Super Resolution, 0/empty — off), `autofilter` and firmware version `ro.vros.build.version`. **Enable** sets `layerFilter 4` and `autofilter 1` for firmware below 207 or `4` for 207 and newer; **Disable** sets `layerFilter 0` and empty `autofilter`. CAS replaces Super Resolution; debug properties may reset after a reboot.
- **Launch tracer** — opens a separate window: choose an installed app (VR/2D/Sys tabs, search), the **Auto launch** or **Manual launch** mode and press **Start trace**. ShizMan launches the game, collects logs and shows a report with a verdict; the report can be copied, saved or sent. The trace helps understand why a game does not start.
- **Keep Wi-Fi debugging on** — on by default. ShizMan checks `adb_wifi_enabled` at startup, periodically through JobScheduler (interval **15, 30, 60, 180 or 360 minutes**) and before every ADB action (connection, port search, installation, file manager, Storage, etc.); if debugging is off, it turns it on again. Requires `WRITE_SECURE_SETTINGS`.
- **Auto-confirm Wi-Fi debugging** — on by default. When debugging is enabled, ShizMan presses “Always allow on this network” in the system dialog itself and keeps the accessibility service active while the switch is on; Wi-Fi debugging is restored after a headset reboot.
- **Open ShizMan at boot** — off by default. Opens ShizMan after the headset boots; the launch delay is set from 0 to 120 s (default 8 s). If other apps also start at boot, ShizMan shows a warning and asks whether to enable it anyway.
- **Keep Wi-Fi on during sleep** — in **Settings → Monitoring and battery**: **Always** keeps Wi-Fi and CPU active with a permanent notification and prevents deep sleep from dropping the connection; **Only while charging** works only while plugged in; **System default** does not change the headset setting.
- **Network-aware watchdog** — when the network is lost, ShizMan resets the stale ADB connection; when the network returns, it wakes the watchdog and restores Wi-Fi debugging and the connection.
- **Stale port protection**: the saved port and mDNS responses are checked against an actually listening localhost port; stale entries (for example after adbd restarts with a different port) are skipped, and auto-connection finds the current port.

![Launch tracer](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/47_launch_tracer.png)

##### 11.10 Storage

The **🗄️ Storage** button in the **Installed games** header opens a separate window: “used / total / free” summary and a colour bar, categories (Download archives and files, ShizGram downloads, backups, game folders, media and screenshots, Android/data|obb|media, apps, QGL and others), folder navigation, compact header with half-width search and section title, bulk actions (Selected: N, **All / Deselect**, Clear cache, Clear data, Delete), **Cleanup** and sort direction beside the view toggle, media preview with ‹/› arrows, and file actions “Open”, “Send”, “Copy”, “Move”, “Delete”. Deletion is performed only after a warning with the exact list of paths and size. In **Apps and data** each app has icon actions: ▶ Launch, ℹ Properties, ⏹ Stop, 🧹 Clear cache, 🧼 Clear data, 🗑 Delete; Stop works only for running apps (including system apps and ShizMan) and asks for an extra red confirmation for system apps and ShizMan. The “Games status” window has VR / 2D / Sys tabs.

![Memory and storage settings](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/48_settings_memory_storage.png)

![Storage](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/44_storage.png)

![Storage archives](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/45_storage_archives.png)

![Storage selection](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/46_storage_selection.png)

![Apps and data in Storage](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/52_storage_apps.png)

##### 11.11 SMB connections

The **“SMB connections”** section stores saved Windows network folders: name, address `\\IP\Share`, user, password and domain. **New connection** adds a profile; **Save password** avoids typing it every time. Profiles are available in the file manager and when saving backups to a PC. Passwords are stored encrypted.

![SMB settings](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/19_settings_smb.png)

![New SMB connection](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/20_smb_new_connection.png)

---

#### 12. Help

The **?** button opens help.

![ShizMan help](https://raw.githubusercontent.com/Varsett/pictures/main/ShizMan/EN/07_help.png)

- ShizMan help contains a table of contents and sections for every major screen, plus a search field with highlighting, a match counter and ◀/▶ navigation.
- **ShizGram help** opens from the ShizMan help and from ShizGram.
- The guide describes buttons, lists, settings and common problems.
- Important names are highlighted.

---

#### 13. Folders and data

| Folder | Contents |
|---|---|
| `Download/ShizMan/<archive>` | Downloaded archives and APK files ready for installation. |
| `Download/ShizMan/Other` | Downloaded text, media, documents and other non-installable files. |
| `Download/ShizManInbox` | Files received from the phone. |
| `Download/ShizManBackups/<package>/<date>/` | Game-data backups (section 7.1). |
| `Download/ShizManBackups/ShizMan-full-<date-time>.shizbackup` | Full encrypted backup: settings, Telegram session and API keys, catalog, GitHub sync settings, catalog list passwords and SMB connections. |
| `Download/ShizMan-settings.json` | Partial export of settings and SMB connections (without Telegram, catalog and GitHub sync settings). |
| `Download/ShizManCatalog` | Exported catalog lists `*.shizlist.json` and encrypted `*.shizlist.enc`. |
| `Download/ShizMan/Monitoring` | Background monitoring CSV recordings. |
| `Download/ShizMan-action-log-<date-time>.txt` | Action log saved from its window. |

Completed archives are not removed when the ShizGram cache is cleared.

---

#### 14. Common questions

**The game is not identified.**
Use **Link** and choose the game from the list. Identification uses the archive name and the game catalog.

**The archive is not installing.**
Run **Quick archive check**; if it reports a missing part, add the missing volume. If extraction reports CRC or data errors, download the archive again.

**A large APK installs slowly or Cancel does not stop the progress bar.**
Update to 1.7.6: large single APK files now install quickly and Cancel freezes the progress bar immediately, removes temporary files and abandons the install session.

**The headset is not connected.**
Open “Connection” and press “Connect to headset”, or tap the “Not connected” status.

**ShizGram shows an old channel list.**
Press **Scan** to refresh the current channel.

**Downloads are queued but only one file is active.**
This is normal: all parts are queued, and the app downloads them as the system allows. The active count and green highlighting show what is actually downloading.

**A download was cancelled.**
Unfinished files are removed. If any entries remain in the window, press **Clear**.

**I signed out of Telegram.**
Downloaded files and the install queue stay. Sign in again in ShizGram.

**The game does not see the restored saves.**
Launch the game, save, close it, restore the backup and launch the game again — some games read saves only at startup.

**Where are game backups stored?**
In `Download/ShizManBackups/<package>/<date>/`; a full settings backup is stored there too as a `*.shizbackup` file. Backups can be saved to a USB drive, an SMB folder or a PC (section 7.1).

---

#### 15. First-time setup and connection scenarios

This section is for the situations where the automatic setup does not work the first time. Read the scenario that matches what you see on the headset.

##### 15.1 Three things you may hear about

- **Developer mode** — a special headset mode that allows ShizMan to install games and connect to the headset. It is usually enabled once from the **Meta Horizon** phone app.
- **Wireless debugging / Wi-Fi debugging** — the headset setting that allows ShizMan to talk to the headset over Wi-Fi. It is inside Developer options.
- **Accessibility / screen code reader** — an optional helper that lets ShizMan read the six-digit pairing code from the screen. It is convenient but **not required**: manual pairing works without it.

##### 15.2 Scenario 1 — normal automatic setup

Use this when the headset has never been paired and everything is available. The easiest way is to press **Connection wizard** in the “Where to start” card — it walks through these steps and shows what is left to do.

1. Enable developer mode for the headset in the **Meta Horizon** app:
   - open the app menu;
   - go to **Devices**;
   - choose your headset;
   - open **Developer Mode** and turn it on.
2. Put on the headset. Open **Settings → System → Developer options**.
3. Turn on **Wireless debugging**.
4. Open ShizMan → **Setup** → **Automatic**.
5. Press **Auto-pair**.
6. If the system asks to enable the screen code reader, allow it. ShizMan continues automatically.
7. Wait for the code window to close and for the header to show **Connected**.
8. If the headset is already paired, this is enough. Open **Install games** or ShizGram.

If any step is missing, continue with the matching scenario below.

##### 15.3 Scenario 2 — “Accessibility” is unavailable or restricted

**Symptoms:** the accessibility switch is greyed out; the system says “Restricted setting”; ShizMan cannot enable the screen code reader.

1. Open the headset **Settings**.
2. Go to **Apps** (or **Apps and notifications**) → **ShizMan**.
3. Do **not** open “Accessibility” here. Open the ShizMan app information page.
4. Press the **⋮** button in the top-right corner.
5. Choose **Allow restricted settings**.
6. Return to ShizMan → **Setup** → **Automatic** and try again.
7. If the **⋮** item is missing or still greyed:
   - update the headset system;
   - restart the headset;
   - try again from the app information page.
8. If accessibility is still unavailable, **ignore it and use manual pairing**. Section 15.6 explains the steps. Manual pairing does not need accessibility.
9. If the headset is already connected to ShizMan, ShizMan can remove the restriction itself. In that case reconnect the headset and try “Auto-pair” again.

**Important:** accessibility is only for reading the code from the screen. It is not needed for installing games or for manual pairing.

##### 15.4 Scenario 3 — “Developer mode” is unavailable

**Symptoms:** there is no **Developer options** in headset settings; “Prepare headset” cannot enable developer mode.

1. Open the **Meta Horizon** app on a phone signed in to the same Meta account as the headset.
2. Open the menu → **Devices** → your headset.
3. Find **Developer Mode** and turn it on.
4. If Meta asks you to create or confirm a developer organization, follow the prompt. Developer mode sometimes requires a verified developer account.
5. Reboot the headset.
6. Open **Settings → System** and check that **Developer options** has appeared.
7. Return to ShizMan → **Setup** → **Prepare headset** or **Auto-pair**.

If Developer Mode is still not available:

- make sure the headset is not using a child or guest account;
- sign in with the main administrator account;
- update the Meta Horizon app and the headset system;
- check that the headset is online;
- if you use a company or school account, ask the administrator to allow developer mode.

Without developer mode the headset cannot be connected for installation. The only alternatives are to enable it from another phone/account with the same rights or to use a computer with USB debugging after developer mode is enabled.

If Meta Horizon already shows Developer Mode as enabled but the headset settings still have no “Developer options”, use scenario 15.4.1.

##### 15.4.1 Scenario 3b — developer mode is on in Meta Horizon, but Android settings has no “Developer options”

This is a separate step: the Meta Horizon app can show Developer Mode as enabled, while Android still hides the “Developer options” menu. Android developer options must be unlocked manually.

1. Open the headset **Settings → System → About headset** (on some versions: **About → Software information**).
2. Find **Build number**.
3. Tap **Build number seven times**.
4. If the system asks for a PIN, password or pattern, enter it.
5. A message such as **“You are now a developer”** should appear.
6. Go back to **Settings → System**. The **Developer options** section should now be visible.
7. Open **Developer options** and enable **Wireless debugging**.
8. Return to ShizMan → **Connection** and connect the headset.

If there is no Build number, or tapping does not work:

- make sure you are using the main administrator account, not a child or guest account;
- update the headset system;
- reboot the headset and look again in **About headset / Software information**;
- if the system says “No need, you are already a developer” but the menu is still missing, reboot the headset;
- if the menu is still missing, the account may be restricted by an administrator — contact the account owner.

**Important:** “Developer mode” in the Meta Horizon app and “Developer options” in Android settings are two different things. Both are needed before wireless debugging can be enabled.

##### 15.5 Scenario 4 — “Wireless debugging” is missing or disabled

**Symptoms:** Developer options exists, but there is no **Wireless debugging**, or the switch does not turn on.

1. Open **Settings → System → Developer options**.
2. Find **Wireless debugging** (on some versions it is called **Wi-Fi debugging**) and turn it on.
3. Confirm the system warning if it appears.
4. Keep the headset on the same Wi-Fi as the phone or computer used for setup.
5. Return to ShizMan → **Connection** → **Connect to headset**.

If the option is missing or greyed:

- in ShizMan open **Settings → Service** and make sure **Keep Wi-Fi debugging on** and **Auto-confirm Wi-Fi debugging** are enabled: ShizMan checks `adb_wifi_enabled` at startup, on a timer (15/30/60/180/360 minutes) and before ADB actions, and skips stale saved and mDNS ports;
- turn **Developer mode** off and on again in the Meta Horizon app;
- reboot the headset;
- update the headset system;
- connect the headset to Wi-Fi and wait a minute;
- disable VPN and guest Wi-Fi;
- if the option is still missing, use the PC fallback:
  1. connect the headset to a computer with a USB cable;
  2. enable **USB debugging** in Developer options;
  3. on the computer run `adb tcpip 5555`;
  4. disconnect USB;
  5. in ShizMan open **Connection** → **Connect via PC port 5555**.

The PC fallback is for advanced users. If you are not comfortable with it, ask someone who can help; the rest of ShizMan works normally after the connection is established.

##### 15.6 Scenario 5 — pairing with a six-digit code

Use this when automatic pairing does not see the headset or when accessibility is unavailable.

1. On the headset open **Settings → System → Developer options**.
2. Tap **Wireless debugging** (on some versions **Wi-Fi debugging**) itself to open its page. If it is a switch, first turn it on, then tap the row again.
3. On the Wireless debugging page press **Pair device with pairing code**.
4. A window appears with an address (IP and port) and a six-digit code. **Do not close this window.**
5. Open ShizMan → **Setup** → **Manual**.
6. Press **Find pairing port**. If the port is not found, enter the port from the window manually.
7. Enter the six-digit code.
8. Press **Pair with code**.
9. Wait for the success message. The headset should now be paired.
10. Return to **Connection** and press **Connect to headset**.

If pairing fails:

- the code may have expired — open the pairing window again and repeat quickly;
- make sure the phone and headset are on the same Wi-Fi;
- turn off VPN and guest networks;
- check that the port and code are entered without spaces;
- restart ShizMan and try again;
- if the headset has both 2.4 GHz and 5 GHz networks, make sure both devices use the same network name and subnet.

##### 15.7 Scenario 6 — automatic pairing cannot find the headset

1. Wake the headset and keep it awake.
2. Make sure the headset and phone/computer are on the same Wi-Fi network.
3. Turn off VPN, “guest Wi-Fi” and network isolation if they are enabled.
4. Open ShizMan → **Connection** → **Connect to headset** and wait 30–60 seconds.
5. If nothing happens, open **Setup → Manual** and pair with the code (section 15.6).
6. Reboot the headset and the router.
7. Check the headset date and time; a wrong date can break pairing.
8. If the headset was paired before but the address changed, press **Find port** or reconnect.

##### 15.8 Scenario 7 — headset was paired before, but now shows “Not connected”

1. Tap the **Not connected** status in the header, or open **Connection**.
2. Press **Connect to headset**.
3. If the old address is stale, press **Find port** and connect again.
4. Make sure the headset is awake and on the same Wi-Fi.
5. Reboot the headset if the connection still fails.
6. If the headset was reset or the network changed, pair again with a new code (section 15.6).

The pairing itself is usually preserved. You normally only need to reconnect, not pair again.

##### 15.9 Scenario 8 — no computer and no phone

The normal path is designed to work without a computer:

1. If you have a phone, enable developer mode in the Meta Horizon app.
2. If you do not have a phone, use another device signed in to the same Meta account to enable developer mode, or ask someone who can access the account.
3. In the headset enable **Wireless debugging**.
4. In ShizMan use **Setup → Automatic → Auto-pair**.
5. If accessibility is unavailable, use **Manual** pairing — it does not need accessibility.

A computer is only needed for the advanced fallback when wireless debugging is unavailable.

##### 15.10 Scenario 9 — new headset or factory reset

1. Complete the headset’s initial Android setup.
2. Sign in with the main Meta account.
3. Enable developer mode in the Meta Horizon app.
4. Enable **Wireless debugging** in the headset.
5. Grant ShizMan access to files again.
6. Pair ShizMan with the headset again (automatic or manual).
7. If you use ShizPhone, open **Receive from phone**, create a **New code** and pair the phone again.

Old settings and saves remain on the headset only if they were not erased by the reset. Before resetting, create **Settings → Backups → Full backup** and copy the `*.shizbackup` file off the headset (to a PC, cloud or USB drive). After reset and initial setup install ShizMan, grant file access, return the backup file to `Download/ShizManBackups`, open **Settings → Backups → Restore full backup**, enter the backup password and press **Reload** after restore. This restores settings, the Telegram account and API keys, catalog lists and sources, GitHub sync settings, source passwords and SMB connections; the partial `ShizMan-settings.json` export cannot restore Telegram, catalog and GitHub sync settings.

##### 15.11 Scenario 10 — “Open” does not open Android settings

Some system dialogs do not allow ShizMan to open Android settings automatically.

1. Open the headset app list.
2. Open the **Settings** app manually.
3. Find **Apps** → **ShizMan** (or the relevant system page).
4. Make the change manually.
5. Return to ShizMan and press **Check connection** or the status in the header.

If you are guided to a specific page, use the same page name in the headset settings.

##### 15.12 Scenario 11 — ShizPhone cannot find the headset

This is the phone connection, not the headset pairing.

1. Open **Receive from phone** in ShizMan and make sure the receiver is running (the button says **Stop receiving**).
2. Make sure the phone and headset are on the same Wi-Fi.
3. In ShizPhone press **Find headset**. If it does not find it, press **Enter IP:port** and type the address shown in ShizMan.
4. Enter the six-digit code.
5. If the code expired, press **New code** in ShizMan and enter the new code in ShizPhone.
6. Turn off VPN and guest Wi-Fi.
7. If the phone still cannot connect, restart ShizPhone, then ShizMan, then the headset.
8. If the headset sleeps during a long transfer, enable **Receive in background** or keep the headset on a charger.

##### 15.13 Scenario 12 — how to check that everything is ready

1. The header says **Connected**.
2. “Access” is green.
3. “Headset” is green.
4. A file is selected, or ShizGram shows a downloaded archive.
5. Open **Install games** and check that **Install game** is available.

If all five points are true, you can install games.

---

#### 16. Version

The current ShizMan version is shown in the main screen header and in settings → Updates; new versions are published in GitHub Releases.

---

© Varset 2026
