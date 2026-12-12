### ShizMan — Full User Guide

Version **1.5.1**

This guide describes every ShizMan screen, button and setting in plain language. It is intended for users, not developers.

---

#### 1. What ShizMan does

ShizMan installs games on a Meta Quest or Android headset without a computer.

It can:

- install games from multi-volume archives, APK files, split APKs and game folders;
- check archives before installation;
- install one game or a queue of several games;
- receive games from an Android phone over Wi-Fi;
- download game archives from Telegram channels with the built-in ShizGram panel;
- manage files with a two-pane file manager;
- show installed games and launch them;
- keep a detailed log of what happened.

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
3. **Open “Setup”** if the headset has never been paired. Use “Automatic” → “Auto-pair”. Follow the on-screen prompts. If something does not work, use the detailed scenarios in section 15.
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

- **ShizMan** and the version number;
- the subtitle “Installing games from multi-volume archives”.

On the right:

| Button | Purpose |
|---|---|
| **File manager** | Opens the two-pane file manager. |
| **Installed games** | Opens the list of installed games. |
| **Receive from phone** | Opens phone pairing and transfer. |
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

- **Auto-pair** — ShizMan opens the pairing code window, reads the code and connects.
- **Screen code** — allows ShizMan to read the six-digit code from the screen.
- **Notification code** — reads the code from a notification when available.
- **Prepare headset** — a one-button wizard: enables developer mode, Wi-Fi debugging, removes the settings restriction, wakes the headset and checks code reading.
- **Pair again** — repeats the procedure.

##### 4.2 Manual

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

- **Choose file** — choose an archive, APK, split APK or game folder.
- Supported archive names include `.zip`, `.7z`, `.rar`, `.zip.001`, `.7z.001`, `.part1.rar`, `.apks`, `.xapk` and `.apkm`.
- After the first file the button becomes **Add more**. Add other games to the queue.
- Remove all files to return to “Choose file”.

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

##### 6.5 Progress and log

- The current operation, percentage and remaining time are shown above the queue.
- The log records errors, warnings and successful actions.
- **Open log** shows the full text.
- **Clear** clears the log.
- **Save** writes the log to Download.

---

#### 7. Installed games

Open the gamepad button in the header.

- The screen lists installed games.
- Use the toggle in the top-right corner to switch between **grid** and **list**.
- **Search** filters games by name or package.
- **Launch** opens the selected game.
- **Back** returns to ShizMan.

If ShizMan opens this screen after an installation, the newly installed game is highlighted.

---

#### 8. File manager

Open the folder button in the header.

The file manager has two independent panes.

##### 8.1 Toolbar

| Button | Purpose |
|---|---|
| **ShizMan** | Returns to the main ShizMan window. |
| **Headset status** | Shows the headset connection and reconnects. |
| **Home** | Opens `/sdcard`. |
| **Select all** | Selects all files in the pane; press again to clear. |
| **Paste** | Pastes copied or cut files into the current folder. |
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

---

#### 9. ShizGram

ShizGram is the built-in Telegram download panel. It downloads archives and sends them to ShizMan for installation.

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

- **Search** filters archives and parts by name.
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
- **Favorite** star;
- **Cover** button;
- **Trailer** button;
- **Description** button;
- **Info** button;
- **Link** button if the game is not identified.

When an archive is expanded, each part has its own checkbox.

##### 9.6 Downloading

- Select an archive or individual parts.
- **Download selected** starts the queue.
- **Download favorites** downloads all favorites from all channels.
- All selected parts are placed in the download queue. The app downloads them in the order the system allows.
- **Pause / Resume** stops and continues the queue.
- **Cancel** asks for confirmation; after confirmation it stops downloads, removes unfinished files and clears the download lists.
- **Downloads** opens the download window.

##### 9.7 Download window

The window shows:

- summary: active downloads, completed files, total size and speed;
- every file with status, size, percentage and speed;
- **Clear** — clears the list; if active downloads exist, choose “Clear everything” or “Finished only”;
- **Show active / Show all** — filters the main game list to active downloads or shows everything;
- **Close**.

Games that are downloading are highlighted in green in the main list. The status “Downloading” is shown only for files that are actually receiving data.

##### 9.8 Where files are saved

- Archives and APK files: `Download/ShizMan/<archive>`.
- Other files (text, media, documents): `Download/ShizMan/Other`, then they open in the default app.
- Finished files are not deleted when the cache is cleared.

##### 9.9 Automatic installation

In ShizMan settings → ShizGram:

- **Install immediately after adding to the queue** — when an archive is fully downloaded, ShizMan queues and installs it automatically.
- **Open the game after installation** — after installation, the installed games screen opens at the new game.

If auto-install is off, the archive is added to the queue and can be installed manually.

---

#### 10. Receive from phone

Open the phone button in the header.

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

Open the gear in the header. Settings are arranged in two columns with spoilers.

##### 11.1 Interface

- **Language** — Russian or English.
- **Row density in ShizManager** — compact, normal or spacious.

##### 11.2 Phone receiving

- **Stop receiving after 30 minutes without data** — saves battery when no file is being sent.

##### 11.3 ShizGram

- **Telegram account** — shows the current account.
- **Open ShizGram** — opens ShizGram for sign-in or channel selection.
- **Sign out** — red button; requires typing `ok` to confirm. The Telegram session is removed; downloaded files and the install queue stay.
- **ShizGram language** — Russian or English.
- **List density** — compact, normal or spacious.
- **Install immediately after adding to the queue** — auto-install downloaded archives.
- **Open the game after installation** — open the installed games list at the new game.
- **Show screenshots button (unavailable)** — reserved option; currently disabled.
- **Scan channel comments** — search for files in comments as well.
- **Show category list** — show category headers in ShizGram; off by default.
- **How many messages to scan** — 1000, 2000, 5000, 10000, 20000 or no limit.
- **Open videos in an external player** — use the system video player.
- **Show “Link” for all games** — show the link button even for identified games.
- **Cache** — message cache size and file cache size; **Clear messages** removes the saved channel list.
- **Import/Export** — saves and restores ShizMan and ShizGram settings.

##### 11.4 Display

- **Show all archive parts** — show every volume in the file picker.
- **Hide completed sections** — collapse completed setup and connection sections into the “Ready” strip.
- **Hide “Where to start” panel** — hides the guide card.
- **Only game names in the queue** — hides sizes and archive details.
- **Files in a separate window** — opens the file manager as a separate panel.
- **Colour file names** — colours names by file type.
- **File palette** — presets and per-type colours.
- **Export settings / Import settings** — backup file `Download/ShizMan-settings.json`.

##### 11.5 Installation

- **Keep screen on during installation** — prevents the headset from sleeping.
- **Check archive before installation** — quick archive validation.
- **Automatically confirm game reinstall** — skips the reinstall question; data is kept.

##### 11.6 Updates

- **Check for ShizMan updates** — automatic check of GitHub Releases.
- **Check now** — manual check.
- **Clear check cache** — removes cached update information.

##### 11.7 Done

**Done** is in the bottom-right corner of the settings window.

---

#### 12. Help

The **?** button opens help.

- ShizMan help contains a table of contents and sections for every major screen.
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
| `Download/ShizMan-settings.json` | Exported settings. |

Completed archives are not removed when the ShizGram cache is cleared.

---

#### 14. Common questions

**The game is not identified.**
Use **Link** and choose the game from the list. Identification uses the archive name and the game catalog.

**The archive is not installing.**
Run **Quick archive check**; if it reports a missing part, add the missing volume. If extraction reports CRC or data errors, download the archive again.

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

---

#### 15. First-time setup and connection scenarios

This section is for the situations where the automatic setup does not work the first time. Read the scenario that matches what you see on the headset.

##### 15.1 Three things you may hear about

- **Developer mode** — a special headset mode that allows ShizMan to install games and connect to the headset. It is usually enabled once from the **Meta Horizon** phone app.
- **Wireless debugging / Wi-Fi debugging** — the headset setting that allows ShizMan to talk to the headset over Wi-Fi. It is inside Developer options.
- **Accessibility / screen code reader** — an optional helper that lets ShizMan read the six-digit pairing code from the screen. It is convenient but **not required**: manual pairing works without it.

##### 15.2 Scenario 1 — normal automatic setup

Use this when the headset has never been paired and everything is available.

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

Old settings and saves remain on the phone/headset only if they were not erased by the reset. Export ShizMan settings before resetting if you want to restore them later.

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

Current version: **1.5.1**.

---

© Varset 2026
