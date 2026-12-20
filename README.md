# DamoSaves

DamoSaves is a Windows desktop app for PS5 save transfers. It uses the GarlicTransfer backend to find a PS5, pair once, browse saves, grab them and restore them. It also has a community save index with 57 games and a clickable save chooser.

> **Status: early release (v0.1.0).** The app is experimental. Read [Limits](#limits) before you use it on your console.

![DamoSaves Dashboard](docs/screenshots/dashboard.png)

## Download

Go to the [Releases](../../releases) page and download `DamoSaves-Setup-0.1.0.exe`.

- Windows 10 or 11, 64-bit.
- Windows asks for admin rights when DamoSaves starts. You need an administrator account.
- The installer is not code-signed. Windows SmartScreen may show a notice. Choose **More info → Run anyway** only if you trust the source.
- You do not need a jailbreak. DamoSaves uses the PS5 Data Transfer feature, so it works on a normal PS5 on the latest firmware. You need a GarlicSaves account.

## Features

- **Console** — a seven-step flow: find PS5, pair, browse, pick a user, pick a save, drop in a modded file, restore. A **Raw messages** drawer shows transfer messages. A **GarlicSaves status bar** shows if the service is online or down, how many jobs wait in the free and priority queues, if the free queue is open or closed, and how many workers are online. It refreshes every 5 seconds.
- **Saves** — 57 games (43 PS5, 14 PS4), each with cover art, platform and region filters, and search.
- **Save chooser** — click the save count (for example **2 saves**) or **Choose save**. Pick one save and see what it contains (money, completion %, level, gear).
- **Save downloads** — when a save has a direct file link, the app downloads it with size and SHA-256 checks. The file is saved to `Downloads\DamoSaves\<titleId>-<id>\` and can be dropped onto the Restore step.
- **GarlicSaves account** — authorize this installation with your own GarlicSaves account in Settings.
- **Settings** — 24 colour themes, 14 background animations, and transfer settings.
- **Support and Discord** pages.

## Screenshots

| Console | Saves |
| --- | --- |
| ![Console Browse](docs/screenshots/console-browse.png) | ![Saves](docs/screenshots/saves.png) |

| Save chooser | Settings |
| --- | --- |
| ![Save chooser](docs/screenshots/save-chooser.png) | ![Settings](docs/screenshots/settings.png) |

| Grabbed + staged mod | Restore |
| --- | --- |
| ![Grabbed](docs/screenshots/grabbed-mod.png) | ![Restore](docs/screenshots/restore.png) |

## Quick start

1. Install DamoSaves and open it. Windows asks for admin rights at launch. DamoSaves uses them to add the local firewall rules for PS5 Data Transfer (UDP 1006, TCP 1004-1005, local subnet only). The installer itself is per-user and does not ask for admin.
2. Put your PS5 on the home screen and connect it to the same Wi-Fi or LAN as your PC.
3. Open **Console → Step 1** and click **Find PS5**. If the scan fails, click **Allow Windows firewall** or enter the PS5 IP address and click **Connect by IP**.
4. Open **Settings → Transfer service**, click **Authorize this installation**, and sign in to GarlicSaves in the browser with the code shown in the app. Pair, Browse and Restore need this step.
5. Go back to **Console**, pair once, then browse, grab, and restore saves. In Step 2, start the pairing listener, allow DamoSaves through Windows Firewall if asked, then on the PS5 open **Settings → System → System Software → Data Transfer** and select **DamoPair**. During restore, select **DamoTransfer** in the PS5 Data Transfer list.

## GarlicSaves account

GarlicSaves retired the old shared worker key. Each installation now needs its own authorization.

1. Open **Settings → Transfer service**.
2. Keep **Use volunteer workers** on and the Worker server URL set to `https://garlicsaves.com`.
3. Click **Authorize this installation**.
4. Click **Open GarlicSaves**, sign in, and enter the code shown in the app. The code expires after 10 minutes.
5. Wait for **Authorized as <name>**.

The app never asks for your GarlicSaves password. The scan works without an account. A jailbroken PS5 with a local oracle can turn off **Use volunteer workers**.

![GarlicSaves authorization](docs/screenshots/garlic-auth-flow.png)

## Save download links

The save chooser reads file links from:

1. `electron/save-sources.json` — bundled local manifest (empty by default).
2. **Settings → Save source feed** — an optional HTTPS URL to a hosted JSON manifest.
3. `downloadUrl` on a save choice in `electron/community-data.js`.

A link with `saveId` applies to one save choice. A link without `saveId` applies to every choice of that game.

```json
{
  "version": 1,
  "sources": [
    {
      "titleId": "PPSA01721",
      "gameId": "gta-v",
      "saveId": "gold-medals",
      "title": "Grand Theft Auto V",
      "url": "https://files.example.com/PPSA01721.zip",
      "fileName": "PPSA01721.zip",
      "size": 815000000,
      "sha256": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
      "format": "zip",
      "source": "Community archive"
    }
  ]
}
```

`url` must be a direct `https://` file link. A web page, login page, JSON error or redirect to HTTP is rejected. Add `size` and `sha256` when possible; both are checked before a file is kept. The downloader rejects HTML and wrong archive types, limits files to 4 GB, and saves atomically.

## Limits

- **Community saves are an index, not a file host.** No public direct save link is bundled for the 57 games. Without a link, the chooser offers **Find this save on GarlicSaves** instead of a fake download.
- **Save descriptions are examples.** The money, completion %, level and gear facts are index data. They were not read from real save files. Check them against real saves before you publish links.
- **PS4 games are index entries only.** Grab and Restore support PS5 saves. PS4 saves use CUSA title IDs.
- **Modded restore is a same-size replacement.** The modded file must be exactly the same byte size as the grabbed save. Decrypting and re-sealing happen before the drop, not in this app.
- **Firmware and pairing.** The app works on the latest PS5 firmware. Pairing shows the PC as **DamoPair** and restore shows it as **DamoTransfer** on the PS5. Do not use a Sony blocking DNS with this tool. Pairing is experimental and may fail on some networks. If it fails, use a decimal PSN account ID or a PS4 USB backup. Do not update a jailbroken PS5 just to use this app.
- **A downloaded community save needs re-signing** to your PSN account before restore.
- **Updates are feed-driven.** Without an update feed URL, the app reports that no feed is connected. It does not self-install updates.
- **Output folder check.** On startup and before each browse, DamoSaves tests that its output folder accepts new files. If the folder is the old default inside OneDrive, or it refuses new files, the app switches to `%APPDATA%\damosaves\saves` and tells you in Raw messages. Change it in **Settings → Transfer service**.
- **Power button and the black PS5 screen.** During Browse or Grab the PS5 can show a black “Transferring data” screen. Press the PS5 power button briefly when the app asks. If a transfer stops, open Raw messages and click **Open log file**; the app writes every message to `transfer.log` in `%APPDATA%\damosaves`.
- **Real PS5 testing.** Discovery, pairing, Browse and Grab were tried on a real PS5 on firmware 14.42. Restore (PC to PS5) was not tried on a real PS5 and was tested with mocks only. PS4 saves were not tried on a real console.

## Run from source

Requirements: Node.js 18+ and Python 3.10+.

```bat
python -m pip install -r requirements.txt
npm install
npm start
```

## Build the Windows installer

On Windows, run:

```bat
build.bat
```

The script runs `npm ci`, checks the code, prepares the bundled Python runtime, and writes `dist\DamoSaves-Setup-0.1.0.exe`. Use `build.bat notest` to skip the code check. Double-click **`Build Installer.vbs`** to run the build with no command window.

## Project layout

| Path | Purpose |
| --- | --- |
| `electron/main.cjs` | Window, IPC, discovery, firewall helper, pairing, downloads, library, updates |
| `electron/preload.cjs` | `window.damo` bridge for the UI |
| `electron/index.html`, `styles.css`, `app.js` | App UI and logic |
| `electron/background.js` | Animated background |
| `electron/community-data.js` | 57-game index with 96 save choices |
| `electron/save-sources.json`, `save_sources.cjs` | Save link manifest and feed loader |
| `electron/community_download.cjs` | Safe save downloader |
| `electron/device_auth.cjs`, `remote_oracle.cjs` | GarlicSaves authorization and worker calls |
| `electron/library.cjs`, `config.cjs`, `prefs.cjs` | Local library, config and preferences |
| `poc/` | Python Data Transfer backend |
| `data/` | PS5 and PS4 title databases |
| `electron/assets/covers/` | Cover art for 57 games |
| `docs/screenshots/` | Screenshots for this README |

App data lives in `%APPDATA%\damosaves`. Grabbed saves go to `Documents\DamoSaves\<hostId>` by default. If that folder is inside OneDrive or refuses new files, the app moves them to `%APPDATA%\damosaves\saves`. You can change the output folder in **Settings → Transfer service**.

## License

DamoSaves is free software under the [GNU General Public License v3.0](LICENSE). It uses code and ideas from [GarlicTransfer](https://github.com/earthonion/GarlicTransfer), which is also under GPL-3.0.

Game cover art and the PS5 image keep their own rights and licenses (see Credits).

## Credits

- **PS5 and DualSense image** (`electron/assets/ps5.png`): based on [PlayStation 5 and DualSense with transparent background.png](https://commons.wikimedia.org/wiki/File:PlayStation_5_and_DualSense_with_transparent_background.png) by Osh33m and Soberian, licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Changes: trimmed and resized.
- **DamoSaves logo**: original artwork made for this app.
- **Game cover art**: used to identify games. All rights remain with the game publishers. Images come from Steam store library covers, plus Astro Bot (Wikipedia), Demon's Souls (Push Square) and EA SPORTS FC 26 (FIFAUTeam).
- **GarlicTransfer** by earthonion: PS5 transfer backend and worker service, under GPL-3.0. DamoSaves is based on its Data Transfer work.
- **PlayStation-Titles** by andshrew: title data under the MIT license (see `data/PlayStation-Titles-LICENSE.txt`).

## Links

- Ziro Hub Discord: https://discord.gg/XrDEm8DXR
- Garlic Saves Discord: https://discord.gg/fxsPGTBbKa
- GarlicSaves: https://garlicsaves.com
- GarlicTransfer: https://github.com/earthonion/GarlicTransfer
