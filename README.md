# DamoSaves
Windows app for PS5 save transfers with GarlicTransfer and a community save browser. Pair, grab and restore saves, and pick saves from a 57-game index.


DamoSaves
DamoSaves is a Windows desktop app for PS5 save transfers. It uses the GarlicTransfer backend to find a PS5, pair once, browse saves, grab them and restore them. It also has a community save index with 57 games and a clickable save chooser.

Status: early release (v0.1.0). The app is experimental. Read Limits before you use it on your console.

DamoSaves Dashboard

Download
Go to the Releases page and download DamoSaves-Setup-0.1.0.exe.

Windows 10 or 11, 64-bit.
The installer is not code-signed. Windows SmartScreen may show a notice. Choose More info → Run anyway only if you trust the source.
Your console must be jailbroken to use Pair, Grab and Restore.
Features
Console — a seven-step flow: find PS5, pair, browse, pick a user, pick a save, drop in a modded file, restore. A Raw messages drawer shows transfer messages.
Saves — 57 games (43 PS5, 14 PS4), each with cover art, platform and region filters, and search.
Save chooser — click the save count (for example 2 saves) or Choose save. Pick one save and see what it contains (money, completion %, level, gear).
Save downloads — when a save has a direct file link, the app downloads it with size and SHA-256 checks. The file is saved to Downloads\DamoSaves\<titleId>-<id>\ and can be dropped onto the Restore step.
GarlicSaves account — authorize this installation with your own GarlicSaves account in Settings.
Settings — 24 colour themes, 14 background animations, and transfer settings.
Support and Discord pages.
Screenshots
Console	Saves
Console Browse	Saves


Save chooser	Settings
Save chooser	Settings


Grabbed + staged mod	Restore
Grabbed	Restore


Quick start
Install DamoSaves and open it.
Put your PS5 on the home screen and connect it to the same Wi-Fi or LAN as your PC.
Open Console → Step 1 and click Find PS5. If the scan fails, click Allow Windows firewall or enter the PS5 IP address and click Connect by IP.
Open Settings → Transfer service, click Authorize this installation, and sign in to GarlicSaves in the browser with the code shown in the app. Pair, Browse and Restore need this step.
Go back to Console, pair once, then browse, grab, and restore saves.
GarlicSaves account
GarlicSaves retired the old shared worker key. Each installation now needs its own authorization.

Open Settings → Transfer service.
Keep Use volunteer workers on and the Worker server URL set to https://garlicsaves.com.
Click Authorize this installation.
Click Open GarlicSaves, sign in, and enter the code shown in the app. The code expires after 10 minutes.
Wait for Authorized as <name>.
The app never asks for your GarlicSaves password. The scan works without an account. A jailbroken PS5 with a local oracle can turn off Use volunteer workers.

GarlicSaves authorization

Save download links
The save chooser reads file links from:

electron/save-sources.json — bundled local manifest (empty by default).
Settings → Save source feed — an optional HTTPS URL to a hosted JSON manifest.
downloadUrl on a save choice in electron/community-data.js.
A link with saveId applies to one save choice. A link without saveId applies to every choice of that game.


JSON
Copy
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
url must be a direct https:// file link. A web page, login page, JSON error or redirect to HTTP is rejected. Add size and sha256 when possible; both are checked before a file is kept. The downloader rejects HTML and wrong archive types, limits files to 4 GB, and saves atomically.

Limits
Community saves are an index, not a file host. No public direct save link is bundled for the 57 games. Without a link, the chooser offers Find this save on GarlicSaves instead of a fake download.
Save descriptions are examples. The money, completion %, level and gear facts are index data. They were not read from real save files. Check them against real saves before you publish links.
PS4 games are index entries only. Grab and Restore support PS5 saves. PS4 saves use CUSA title IDs.
Modded restore is a same-size replacement. The modded file must be exactly the same byte size as the grabbed save. Decrypting and re-sealing happen before the drop, not in this app.
Pairing is experimental. It is Windows-only and may fail on some firmware or networks. If it fails, use a decimal PSN account ID or a PS4 USB backup.
A downloaded community save needs re-signing to your PSN account before restore.
Updates are feed-driven. Without an update feed URL, the app reports that no feed is connected. It does not self-install updates.
Not tested on a real PS5. Discovery, pairing, grab and restore were tested with mocks only. No real PS5 was available during development.
Run from source
Requirements: Node.js 18+ and Python 3.10+.


bat
Copy
python -m pip install -r requirements.txt
npm install
npm start
Build the Windows installer
On Windows, run:


bat
Copy
build.bat
The script runs npm ci, checks the code, prepares the bundled Python runtime, and writes dist\DamoSaves-Setup-0.1.0.exe. Use build.bat notest to skip the code check. Double-click Build Installer.vbs to run the build with no command window.

Project layout
Path	Purpose
electron/main.cjs	Window, IPC, discovery, firewall helper, pairing, downloads, library, updates
electron/preload.cjs	window.damo bridge for the UI
electron/index.html, styles.css, app.js	App UI and logic
electron/background.js	Animated background
electron/community-data.js	57-game index with 96 save choices
electron/save-sources.json, save_sources.cjs	Save link manifest and feed loader
electron/community_download.cjs	Safe save downloader
electron/device_auth.cjs, remote_oracle.cjs	GarlicSaves authorization and worker calls
electron/library.cjs, config.cjs, prefs.cjs	Local library, config and preferences
poc/	Python Data Transfer backend
data/	PS5 and PS4 title databases
electron/assets/covers/	Cover art for 57 games
docs/screenshots/	Screenshots for this README


App data lives in %APPDATA%\DamoSaves. Grabbed saves default to Documents\DamoSaves\<hostId>.

Credits
PS5 and DualSense image (electron/assets/ps5.png): based on PlayStation 5 and DualSense with transparent background.png by Osh33m and Soberian, licensed under CC BY-SA 4.0. Changes: trimmed and resized.
DamoSaves logo: original artwork made for this app.
Game cover art: used to identify games. All rights remain with the game publishers. Images come from Steam store library covers, plus Astro Bot (Wikipedia), Demon's Souls (Push Square) and EA SPORTS FC 26 (FIFAUTeam).
GarlicTransfer: PS5 transfer backend and worker service.
Links
Ziro Hub Discord: https://discord.gg/XrDEm8DXR
Garlic Saves Discord: https://discord.gg/fxsPGTBbKa
GarlicSaves: https://garlicsaves.com
GarlicTransfer: https://github.com/earthonion/GarlicTransfer
