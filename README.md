# ✈️ Pocket Pilots Webhook

[![Latest Release](https://img.shields.io/github/v/release/Fire0x/Pocket-Pilots-Webhook-Public?label=Download%20Latest%20Release&color=38bdf8&style=for-the-badge)](https://github.com/Fire0x/Pocket-Pilots-Webhook-Public/releases/latest)
[![Platform: Windows](https://img.shields.io/badge/Platform-Windows-0078d4?style=for-the-badge)](#quick-start-2-minutes)
[![ToS Safe: 100% Read-Only](https://img.shields.io/badge/Pocket%20Pilots%20ToS-100%25%20Read--Only-22c55e?style=for-the-badge)](#safety-privacy--pocket-pilots-tos)
[![Zero Open Ports](https://img.shields.io/badge/Network-Zero%20Open%20Ports-f59e0b?style=for-the-badge)](#safety-privacy--pocket-pilots-tos)

A lightweight, **100% read-only** Windows companion app for **Pocket Pilots** that automatically sends live flight updates, progress cards, landing summaries, and arrival pings to **Discord** — plus live `.txt` flight overlays for **OBS Studio**.

> **Releases-Only Repository:** Download the ready-to-run standalone Windows `.exe` directly from the **[Releases](https://github.com/Fire0x/Pocket-Pilots-Webhook-Public/releases/latest)** page — no Node.js, coding, or setup tools required. Full release changelogs are posted with each release on [GitHub Releases](https://github.com/Fire0x/Pocket-Pilots-Webhook-Public/releases).

---

## ✨ Key Features

- **Live Discord Flight Updates (1 or 2 Channels):**
  - Posts **Takeoff Alerts**, live-updating **Live Flight Cards** (progress bar, phase, altitude, speed, heading, ATC, mission, optional Detailed telemetry with wind/fuel/AGL/VS/Night/IMC/deadlines), and **Completed Flight Summaries** with customizable **Career Totals** — plus automatic **Company Contribution & Take-Home** lines whenever a company job cut applies (hidden automatically when flying solo).
  - Displays unambiguous **Airport Local Time** (e.g., `AST (UTC-4)`, `EST (UTC-5)`, `AEST (UTC+10)` — toggleable) alongside **dynamic Discord timestamps** that automatically render in every viewer's own timezone.
  - **Smarter 3-Layer Flight ETAs:** Combines wind-adjusted takeoff projections, rolling measured ground speed in cruise, and altitude-scaled descent timing so Est. Arrival stays accurate across both short hops and high-altitude jet cruises.
- **Dedicated `🏢 Company` Tab — Company Flights, Donations, Purchases & Fixed-UTC Reminder:**
  - **Company Flight Webhook:** Optionally share flights (Landing ON by default, Takeoff & Crash optional, with an optional *"only if earned company funds (+$)"* filter) to your Company Discord showing trip funds added and treasury before → after while keeping personal career totals private by default.
  - **Company Donations & Purchases:** Independent toggles with optional custom Bot Names, Avatars, and override Webhook URLs — strictly tracks only your own callsign's numeric counters so multiple company pilots can run the app without double-posting each other.
  - **Daily Company Donation Reminder (Fixed UTC — No DST):** Runs on a fixed UTC schedule (default `00:00 UTC` with live local-time equivalent — **UTC never observes Daylight Saving Time**), automatically skips if you already donated during the current UTC cycle, catches up once if opened later that UTC day, and supports Main, Company, or Dedicated Reminder webhooks plus optional `<@USER_ID>` ping and Windows Pop-Up/Chime.
- **Discord Notification Pings & Custom Ping Messages:**
  - **Tag me on Discord when my plane lands or crashes:** Sends a real Discord `@mention` notification on touchdown or crash across every Live Card mode.
  - **Ping at Est. Arrival if Pocket Pilots is minimized or closed:** Sends a one-time amber **`⏰ Est. Arrival Reached`** reminder ping if the game stops saving and your ETA passes — then posts your real Completed Flight Summary silently when you reopen the game (no duplicate ping!).
  - **Custom Ping Templates:** Personalize your Landing, Crash, Est. Arrival, and Daily Company Reminder ping messages with placeholders (`{mention}`, `{callsign}`, `{from}`, `{dest}`, `{at}`, `{atName}`, `{reg}`, `{type}`, `{company}`, `{utcTime}`, `{treasury}`).
- **Custom Embed Accent Colors, Bot Names & Avatars:**
  - Pick custom hex colors for **Takeoff**, **Live Card**, **Landing**, **Crash**, **Parked**, **Est. Arrival**, **Company Donation**, **Company Purchase**, and **Daily Reminder** embeds (with per-color `↺` reset & Reset All Colors).
  - Use **1 shared Bot Name & Avatar** or **2 distinct Bot Names & Avatars** (separate look for Alerts vs. Live Cards) across either **1 single webhook** or **2 separate webhooks**.
  - *Note:* Discord's Webhook API requires a direct `https://` image URL (`.png`, `.jpg`, `.webp`, or `.gif`) for bot avatars — leave blank to keep the icon configured in Discord.
- **Optional Windows Desktop Pop-Ups & Custom Chimes (Independent Toggles):**
  - Enable **Windows Desktop Pop-Up Notifications** and/or **Notification Chimes** independently (use Pop-Ups only, Chimes only, or both) for **Landing**, **Crash**, **Minimized ETA**, and optional **Daily Company Reminder** — **clicking a flight pop-up automatically restores & focuses your Pocket Pilots game window** (with an option to also launch Pocket Pilots via Steam if closed, plus a **🔔 Test Pop-Up** button).
  - Choose from 5 gentle built-in chimes (**Cabin Chime**, **Cockpit Ping**, **Soft Bell**, **Triple Chime**, **Radar Blip**) **or import your own `.mp3`, `.wav`, `.ogg`, `.m4a`, or `.webm` sound** with **▶ Preview / ⏹ Stop**, a gentle **35% default Application Volume** slider, and a saved Mute toggle (works even while minimized in the tray!).
- **Optional Always-On-Top Flight Mini HUD Overlay:**
  - Float a slim, draggable aviation HUD bar (`540×74`) over other windows showing live route (`FROM → DEST`), progress bar, remaining distance, speed, altitude, aircraft, and a clickable ETA pill (**Both / Local / Game**).
  - Includes live **HUD Opacity (`65%–100%`)**, **Lock Mini HUD Position** (Settings & System Tray) to prevent accidental dragging, **Auto-Hide on Ground**, and an automatic amber **`PAUSED`** badge & progress bar if your game save stops updating mid-flight.
- **Built-In Local Flight Logbook + CSV Export:**
  - Automatically logs completed flights and crashes locally in **`flight-log.json`** (route, aircraft, duration, distance, payout, **Company Cut `$` / `%` & after-cut take-home**, and `🧈 Butter` / `🗺️ New Airport` / `🌙 Night` / `☁️ IMC` tags) with debounced search, **Filtered Totals**, clickable **column sorting** (`Date`, `Time / Dist`, `Earnings`), a **`🏢 Company Cut`** filter, 100-flight pagination, and 1-click **Export CSV**.
- **In-App Update Notifications & 1-Click Streaming Auto-Update:**
  - Automatically checks GitHub Releases on startup and lets portable `.exe` users click **Download & Update Now** (streams directly to disk with low RAM usage and **SHA-256 verification**) to update in place while keeping `config.json`, `runtime-state.json`, `flight-log.json`, and `sounds\` untouched!
- **OBS Studio `.txt` Overlays:**
  - Automatically writes `flight-status.txt` right next to the `.exe` with customizable Flying & Parked templates (`{callsign}`, `{company}`, `{from}`, `{dest}`, `{phase}`, `{progress}`, `{toGoNm}`, `{altFt}`, `{iasKt}`, `{etaMin}`, and more) plus a 1-click **`📋 Copy Path`** button.
- **1-Click Launch / Focus Pocket Pilots (Steam):**
  - Launch Pocket Pilots via Steam directly from the **Dashboard** or **System Tray** right-click menu — or bring your minimized game window straight to the front if it's already running.
- **Reorganized Guides, Live Visual Mockups, Patch Notes & Everyday Polish:**
  - Browse 3 collapsible guides (**✈️ Personal Guide**, **🏢 Company Guide** with **Live Visual Company Discord Mockups**, and **⚙️ General, OBS & Backup Guide**) plus plain-English release summaries in the **Patch Notes** tab.
  - Includes a sticky **Unsaved Changes** banner with **`Ctrl+S`** quick-save, remembered **window size & position** (multi-monitor safe), **UI Text Size** scaling (`Compact 92%` / `Normal 100%` / `Large 112%`), **Activity Log `All / Errors` filter & `📋 Copy Log`**, live relative timestamps, and a **`👁️` Peek** button for newly typed Webhook URLs (saved URLs stay hidden).
- **Lightweight & Zero-Overhead Performance:**
  - Unused Chromium GPU acceleration is disabled so **100% of your GPU/VRAM** stays free for Pocket Pilots and OBS, mid-flight disk writes are throttled to protect SSDs, audio sleeps when idle, and it opens **zero local network ports**.

---

## 🃏 Live Card Behavior Modes

| Mode | Webhooks Needed | How It Behaves in Discord |
| :--- | :---: | :--- |
| **Ephemeral Live Card ★** *(Recommended Default)* | 1 or 2 | Posts permanent **Takeoff Alert**, shows a temporary **Live Flight Card** after your Live Update Interval (e.g. 60s), edits it while airborne, then deletes the temporary card on landing and posts the permanent **Completed Flight Summary**. |
| **Single Persistent Card** | 2 *(Required)* | Posts permanent **Takeoff** & **Completed Flight Summary** alerts to your Main channel (`#flight-log`), while keeping **1 always-visible card** in your Live channel (`#live-flight`) that edits in place between Airborne and Parked. |
| **Per-Flight Living Card** | 1 or 2 | Posts 1 fresh **Live Flight Card** per flight, edits it in place while airborne, and converts that exact same message into the permanent **Completed Flight Summary** on landing. |

---

## 🧠 Smart Everyday Behavior (Close, Minimize, Reopen & Edge Cases)

- **Closing the App (`X` Button):**
  - Choose in **Settings → App Behavior & Tray** (or system tray right-click menu) whether clicking **`X`** **minimizes quietly to the Windows system tray** (default) or **exits completely** and removes the tray icon.
  - While hidden in the tray, invisible UI redraws pause automatically to save CPU/RAM while Discord webhooks and OBS `.txt` updates keep running 100% normally (and the dashboard syncs instantly the moment you reopen it).
- **Closing & Reopening Mid-Flight (No Double-Ups):**
  - Every confirmed Discord Takeoff, Live Card, Landing, Crash, and Est. Arrival reminder is recorded locally in **`runtime-state.json`** right inside your app folder (only after Discord confirms delivery).
  - Reopening the app mid-flight — or after a PC reboot — skips already-posted Takeoffs, resumes editing your existing Live Flight Card (or any remaining post-Takeoff delay timer), and prevents duplicate Landing summaries or duplicate pings.
- **Minimizing or Closing Pocket Pilots Mid-Flight:**
  - Pocket Pilots pauses its game loop and stops updating `save.main.json` whenever its window is minimized or closed.
  - If you're airborne and saves pause for **≥ 2.5 minutes**, the **Dashboard** displays a clear amber notice (`⏸️ Pocket Pilots appears minimized or closed`) and the **Flight Mini HUD** switches to an amber **`PAUSED`** badge so you immediately know the tracker isn't frozen — and if **Ping at Est. Arrival** is enabled, Discord pings you when your ETA arrives so you know to reopen the game and finish landing.
  - *Tip:* Leave Pocket Pilots **open behind other windows** (un-minimized) if you want continuous live mid-flight progress updates!
- **Crashes vs. Cancelled / Aborted Flights:**
  - **Crashes** post a distinct red **`💥 Crash Report`** embed (with your Discord ping if Landing/Crash pings are enabled) and clean up any temporary Live Card — never a fake "Completed Flight Summary".
  - **Cancelled / Aborted flights** silently clean up the temporary Live Flight Card without posting a fake summary or ping.
- **Deleted Discord Messages or Temporary Outages:**
  - If someone manually deletes an active Live Flight Card in Discord (HTTP 404), the tracker automatically creates a fresh card on the next update.
  - If Discord is temporarily unreachable, failed posts are never falsely marked as sent and recover cleanly.

---

## 🚀 Quick Start (2 Minutes)

1. **Download:** Grab the latest portable `.exe` from **[GitHub Releases](https://github.com/Fire0x/Pocket-Pilots-Webhook-Public/releases/latest)** and place it in any normal writable folder (for example, `Documents\PocketPilotWebhook\`).
2. **Launch:** Double-click the `.exe` to open **Pocket Pilots Webhook**.
   > **Windows SmartScreen Note:** Because this is a free, unsigned community release, Windows Defender SmartScreen may show *"Windows protected your PC"* on first launch. Click **More info → Run anyway** to start.
3. **Connect Discord:**
   - In Discord: **Channel Settings (⚙️) → Integrations → Webhooks → New Webhook → Copy Webhook URL**.
   - In **Pocket Pilots Webhook → Discord Bots**: paste your **Main Webhook URL** *(and optional **Live Card Webhook URL** for 2-channel mode)*, click **Save Settings**, and test with **Test Takeoff**, **Test Landing**, or **Test Live Card**.
4. **Optional — Enable Company Webhooks & Daily UTC Donation Reminder:**
   - Open the **🏢 Company** tab to connect your Company Discord Webhook for company flight summaries, donations, purchases, and/or a fixed-UTC daily donation reminder (with built-in Test buttons that work even while flying solo).
5. **Optional — Enable Discord Pings:**
   - In Discord: **User Settings → Advanced → Developer Mode ON** → right-click your profile → **Copy User ID**.
   - Check **Tag me on Discord when my plane lands or crashes**, **Ping at Est. Arrival if Pocket Pilots is minimized or closed**, or **both**, paste your numeric User ID, and click **Save Settings** *(or press `Ctrl+S`)*.
6. **Optional — Add OBS Overlay:**
   - Click **📋 Copy Path** next to the OBS `.txt` preview on the Dashboard or **Settings → OBS Overlay**.
   - In OBS Studio, add a **Text (GDI+)** source → check **Read from file** → paste the path to `flight-status.txt` *(choose your font, color, and outline directly in OBS)*.

---

## 🔄 Updating to a New Version

Your settings live outside the `.exe` right inside your app folder, so upgrading never wipes your setup — and older `config.json` files are **automatically upgraded** with any new defaults (with a safety backup saved first).

### Option A — 1-Click Auto-Update Inside the App *(Easiest)*
1. When a new version is released on GitHub, an **`⬆️ Update vX.Y.Z`** pill appears in the top bar (or click **Check for Updates** in **Settings → App Updates**).
2. Click **Download & Update Now** — the app downloads the official release, verifies its **SHA-256 checksum**, swaps the `.exe` in place, and relaunches automatically.
3. Your `config.json`, `runtime-state.json`, `flight-log.json`, and `sounds\` stay untouched with zero double-ups.

### Option B — Copy Files Manually *(Self-Contained Folders)*
1. Open your old version's folder (or right-click the old tray icon → **Open Data Folder**).
2. Copy **`config.json`** and **`runtime-state.json`** (plus **`flight-log.json`** and **`sounds\`** if you use them) into the new version's folder right next to the new `.exe`.
3. Launch the new `.exe` — your settings, active Discord Live Card ID, posted flight history, logbook, custom sounds, and learned cruise speeds carry over seamlessly.

### Option C — Transfer Inside the App
1. Open your **old version** → **Settings → Config Backup** *(or Guide & Features → Section 7 in older builds)* → click **Export Full Backup**.
2. Open the **new version** → **Settings → Config Backup** → click **Import Old Config (`config.json`)** and pick the backup file *(or browse directly to your old folder's `config.json` — its sibling `runtime-state.json` is imported automatically!)*.

### Which Files to Move Over (and Why)

| File | Move to New Folder? | Why? |
| :--- | :---: | :--- |
| **`config.json`** | **Required** | Stores all your personal settings: Personal & Company Discord Webhook URL(s), Bot Names & Avatar URLs, Embed Colors, Discord User ID & Ping Templates, Live Card mode, Career Totals, Daily UTC Reminder settings, Notification Volume/Mute, Mini HUD Opacity/Lock/Position, UI Text Size, Window Bounds, OBS templates, and Close-to-Tray preference. Automatically upgraded on launch. |
| **`runtime-state.json`** | **Strongly Recommended** | Remembers your active Discord Live Flight Card message ID, confirmed posted Takeoff/Landing/Crash history (so updating mid-flight or in Single Persistent mode **never posts duplicates** in your channel), Company UTC donation/reminder cycle memory, and auto-learned per-aircraft cruise speeds for accurate Takeoff ETAs. |
| **`flight-log.json`** | **Recommended** *(if using Logbook)* | Stores your local **Flight Logbook** history (routes, durations, butter landings, new airports, earnings). |
| **`sounds\`** *(folder)* | **Optional** *(if you added custom audio)* | Holds any custom `.mp3`, `.wav`, `.ogg`, `.m4a`, or `.webm` notification sounds you imported. |
| **`flight-status.txt`** | *Not needed* | Automatically regenerated immediately from your live Pocket Pilots save. *(Only update your OBS Text source path if the new folder name changed.)* |
| **`config.backup-vX.json` / `config.pre-import-backup.json`** | *Not needed* | Old safety backups from previous upgrades/imports — safe to leave in the previous folder. |
| **Old `.exe` / `HOW-TO-UPDATE.txt`** | *Do not copy* | Replaced by the newer versions already inside the new release folder. |

> **Where Your Files Live:** In any normal writable folder (e.g., `Documents\PocketPilotWebhook\`), all files stay **100% self-contained right next to the `.exe`**. If placed in a read-only folder like `Program Files`, user files fall back to `%APPDATA%\Pocket Pilots Webhook\`.

---

## 🛡️ Safety, Privacy & Pocket Pilots ToS

This app is built to respect the official **[Pocket Pilots Terms](https://pilots.nimblebit.com/terms.html)** and **[NimbleBit Terms](https://nimblebit.com/terms/)**. Here is how it lines up with the exact sections of the Pocket Pilots Terms:

| Pocket Pilots Terms Section | What the Terms Say | How Pocket Pilots Webhook Complies |
| :--- | :--- | :--- |
| **[Your career](https://pilots.nimblebit.com/terms.html)** | Keep your sign-in, sync codes, and invite codes private. | **Never reads or shares private account data** — ignores `pid`, `acct`, sync codes, company invite codes (`company.code`), company logs, and other company members' records. Only reads your own pilot's public flight display info, your own numeric company counters, and public treasury totals. |
| **[Play fair](https://pilots.nimblebit.com/terms.html)** | *"Don’t use bots, scripts or automation, exploit bugs, or interfere with the game’s servers."* / *"Never automate a career."* | **100% passive & read-only** — never sends input to the game, never automates flights or careers, never modifies `save.main.json`, and never connects to or interferes with NimbleBit's servers. |
| **[Our game](https://pilots.nimblebit.com/terms.html)** | *"Don’t copy, scrape, decompile or reverse-engineer"* NimbleBit's code, art, models, sounds, maps, or data. | **Zero game assets bundled or modified** — never patches game files, injects into memory, or redistributes any Pocket Pilots code, art, maps, or audio. Reads only your local `%APPDATA%\Pocket Pilots\flash\keep\save.main.json`. |

- **Minimal Network Footprint:** Opens **zero local ports** and only communicates with the Discord Webhook URL(s) you paste in — plus an optional (toggleable) read-only check against GitHub Releases for app updates.
- **Keep `config.json` Private:** Never share your personal `config.json` publicly (it contains your Discord Webhook URLs and Discord User ID). Use **Export Without Webhooks** in **Settings → Config Backup** to share templates or settings safely with friends.
- **Official Terms Always Govern:** Always review the official **[Pocket Pilots Terms](https://pilots.nimblebit.com/terms.html)** and **[NimbleBit Terms](https://nimblebit.com/terms/)** yourself — NimbleBit has the final say on its rules and may update them at any time.

### 🔐 Verifying Your Download (VirusTotal & SHA-256)
Every release on [GitHub Releases](https://github.com/Fire0x/Pocket-Pilots-Webhook-Public/releases) includes **VirusTotal scan links** and **SHA-256 checksums** for both the `.zip` archive.

To verify that your downloaded file matches the official release on Windows PowerShell:
```powershell
Get-FileHash ".\Pocket Pilots Webhook vX.Y.Z.zip" -Algorithm SHA256
```
Compare the output hash against the **SHA-256 Checksums** listed on that release page (and check the linked VirusTotal scan report).

> **Note on Unsigned Portable `.exe` Scans:** Because this is a free, unsigned community Electron build, 1–3 small heuristic antivirus engines on VirusTotal may occasionally flag generic unsigned installers even when major engines (Microsoft Defender, Malwarebytes, Bitdefender, Kaspersky, ESET) report clean. Always verify the SHA-256 hash matches the release page.

---

## 💬 Releases, Feedback & Disclaimer

- **Downloads & Release Notes:** [GitHub Releases](https://github.com/Fire0x/Pocket-Pilots-Webhook-Public/releases)
- **Bug Reports & Feature Ideas:** [GitHub Issues](https://github.com/Fire0x/Pocket-Pilots-Webhook-Public/issues)

*Pocket Pilots Webhook is an unofficial, fan-made companion tool and is not affiliated with, endorsed by, or supported by NimbleBit.*
