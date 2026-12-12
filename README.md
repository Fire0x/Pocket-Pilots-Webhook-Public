# ✈️ Pocket Pilot Webhook

[![Latest Release](https://img.shields.io/github/v/release/Fire0x/Pocket-Pilot-Webhook-Public?label=Download%20Latest%20Release&color=38bdf8&style=for-the-badge)](https://github.com/Fire0x/Pocket-Pilot-Webhook-Public/releases/latest)
[![Platform: Windows](https://img.shields.io/badge/Platform-Windows-0078d4?style=for-the-badge)](#quick-start-2-minutes)
[![ToS Safe: 100% Read-Only](https://img.shields.io/badge/Pocket%20Pilots%20ToS-100%25%20Read--Only-22c55e?style=for-the-badge)](#safety-privacy--pocket-pilots-tos)
[![Zero Open Ports](https://img.shields.io/badge/Network-Zero%20Open%20Ports-f59e0b?style=for-the-badge)](#safety-privacy--pocket-pilots-tos)

A lightweight, **100% read-only** Windows companion app for **Pocket Pilots** that automatically sends live flight updates, progress cards, landing summaries, and arrival pings to **Discord** — plus live `.txt` flight overlays for **OBS Studio**.

> **Releases-Only Repository:** Download the ready-to-run standalone Windows `.exe` directly from the **[Releases](https://github.com/Fire0x/Pocket-Pilot-Webhook-Public/releases/latest)** page — no Node.js, coding, or setup tools required. Full release changelogs are posted with each release on [GitHub Releases](https://github.com/Fire0x/Pocket-Pilot-Webhook-Public/releases).

---

## ✨ Key Features

- **Live Discord Flight Updates (1 or 2 Channels):**
  - Posts **Takeoff Alerts**, live-updating **Live Flight Cards** (progress bar, phase, altitude, speed, heading, ATC, mission, optional Detailed telemetry with wind/fuel/AGL/VS/Night/IMC/deadlines), and **Completed Flight Summaries** with customizable **Career Totals**.
  - Displays unambiguous **Airport Local Time** (e.g., `AST (UTC-4)`, `EST (UTC-5)`, `AEST (UTC+10)` — toggleable) alongside **dynamic Discord timestamps** that automatically render in every viewer's own timezone.
  - Auto-learns per-aircraft cruise speeds for accurate Takeoff **Est. Arrival** times.
- **Discord Notification Pings (2 Independent Toggles, 1 Discord User ID):**
  - **Tag me on Discord when my plane lands or crashes:** Sends a real Discord `@mention` notification on touchdown or crash across every Live Card mode.
  - **Ping at Est. Arrival if Pocket Pilots is minimized or closed:** Sends a one-time amber **`⏰ Est. Arrival Reached`** reminder ping if the game stops saving and your ETA passes — then posts your real Completed Flight Summary silently when you reopen the game (no duplicate ping!).
- **Custom Bot Names & Avatar Images:**
  - Use **1 shared Bot Name & Avatar** or **2 distinct Bot Names & Avatars** (separate look for Alerts vs. Live Cards) across either **1 single webhook** or **2 separate webhooks**.
  - *Note:* Discord's Webhook API requires a direct `https://` image URL (`.png`, `.jpg`, `.webp`, or `.gif`) for bot avatars — leave blank to keep the icon configured in Discord.
- **OBS Studio `.txt` Overlays:**
  - Automatically writes `flight-status.txt` right next to the `.exe` with customizable Flying & Parked templates (`{callsign}`, `{company}`, `{from}`, `{dest}`, `{phase}`, `{progress}`, `{toGoNm}`, `{altFt}`, `{iasKt}`, `{etaMin}`, and more).
- **Built-In Live Visual Discord Mockups & Setup Guide:**
  - Preview exactly how your Discord embeds will look using your real flight data and current settings right inside the **Guide & Features** tab before going live.
- **Lightweight & Zero-Overhead Performance:**
  - Unused Chromium GPU acceleration is disabled so **100% of your GPU/VRAM** stays free for Pocket Pilots and OBS, and it opens **zero local network ports**.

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
  - Choose on the **Dashboard** (or system tray right-click menu) whether clicking **`X`** **minimizes quietly to the Windows system tray** (default) or **exits completely** and removes the tray icon.
  - While hidden in the tray, invisible UI redraws pause automatically to save CPU/RAM while Discord webhooks and OBS `.txt` updates keep running 100% normally (and the dashboard syncs instantly the moment you reopen it).
- **Closing & Reopening Mid-Flight (No Double-Ups):**
  - Every confirmed Discord Takeoff, Live Card, Landing, Crash, and Est. Arrival reminder is recorded locally in **`runtime-state.json`** right inside your app folder (only after Discord confirms delivery).
  - Reopening the app mid-flight — or after a PC reboot — skips already-posted Takeoffs, resumes editing your existing Live Flight Card (or any remaining post-Takeoff delay timer), and prevents duplicate Landing summaries or duplicate pings.
- **Minimizing or Closing Pocket Pilots Mid-Flight:**
  - Pocket Pilots pauses its game loop and stops updating `save.main.json` whenever its window is minimized or closed.
  - If you're airborne and saves pause for **≥ 2.5 minutes**, the **Dashboard** displays a clear amber notice (`⏸️ Pocket Pilots appears minimized or closed`) so you immediately know the tracker isn't frozen — and if **Ping at Est. Arrival** is enabled, Discord pings you when your ETA arrives so you know to reopen the game and finish landing.
  - *Tip:* Leave Pocket Pilots **open behind other windows** (un-minimized) if you want continuous live mid-flight progress updates!
- **Crashes vs. Cancelled / Aborted Flights:**
  - **Crashes** post a distinct red **`💥 Crash Report`** embed (with your Discord ping if Landing/Crash pings are enabled) and clean up any temporary Live Card — never a fake "Completed Flight Summary".
  - **Cancelled / Aborted flights** silently clean up the temporary Live Flight Card without posting a fake summary or ping.
- **Deleted Discord Messages or Temporary Outages:**
  - If someone manually deletes an active Live Flight Card in Discord (HTTP 404), the tracker automatically creates a fresh card on the next update.
  - If Discord is temporarily unreachable, failed posts are never falsely marked as sent and recover cleanly.

---

## 🚀 Quick Start (2 Minutes)

1. **Download:** Grab the latest portable `.exe` from **[GitHub Releases](https://github.com/Fire0x/Pocket-Pilot-Webhook-Public/releases/latest)** and place it in any normal writable folder (for example, `Documents\PocketPilotWebhook\`).
2. **Launch:** Double-click the `.exe` to open **Pocket Pilot Webhook**.
   > **Windows SmartScreen Note:** Because this is a free, unsigned community release, Windows Defender SmartScreen may show *"Windows protected your PC"* on first launch. Click **More info → Run anyway** to start.
3. **Connect Discord:**
   - In Discord: **Channel Settings (⚙️) → Integrations → Webhooks → New Webhook → Copy Webhook URL**.
   - In **Pocket Pilot Webhook → Discord Bots**: paste your **Main Webhook URL** *(and optional **Live Card Webhook URL** for 2-channel mode)*, click **Save Settings**, and test with **Test Takeoff**, **Test Landing**, or **Test Live Card**.
4. **Optional — Enable Discord Pings:**
   - In Discord: **User Settings → Advanced → Developer Mode ON** → right-click your profile → **Copy User ID**.
   - Check **Tag me on Discord when my plane lands or crashes**, **Ping at Est. Arrival if Pocket Pilots is minimized or closed**, or **both**, paste your numeric User ID, and click **Save Settings**.
5. **Optional — Add OBS Overlay:**
   - In OBS Studio, add a **Text (GDI+)** source → check **Read from file** → select `flight-status.txt` in your app folder.

---

## 🔄 Updating to a New Version

Your settings live outside the `.exe` right inside your app folder, so upgrading never wipes your setup — and older `config.json` files are **automatically upgraded** with any new defaults (with a safety backup saved first).

### Option A — Copy Files Manually *(Recommended for Self-Contained Folders)*
1. Open your old version's folder (or right-click the old tray icon → **Open Data Folder**).
2. Copy **both `config.json` and `runtime-state.json`** into the new version's folder right next to the new `.exe`.
3. Launch the new `.exe` — your settings, active Discord Live Card ID, posted flight history, and learned cruise speeds carry over seamlessly with zero double-ups.

### Option B — Transfer Inside the App
1. Open your **old version** → **Guide & Features → Section 7** → click **Export Full Backup**.
2. Open the **new version** → **Guide & Features → Section 7** → click **Import Old Config (`config.json`)** and pick the backup file *(or browse directly to your old folder's `config.json` — its sibling `runtime-state.json` is imported automatically!)*.

### Which Files to Move Over (and Why)

| File | Move to New Folder? | Why? |
| :--- | :---: | :--- |
| **`config.json`** | **Required** | Stores all your personal settings: Discord Webhook URL(s), Bot Names & Avatar URLs, Discord User ID for pings, Live Card mode, Career Totals, OBS templates, and Close-to-Tray preference. Automatically upgraded on launch. |
| **`runtime-state.json`** | **Strongly Recommended** | Remembers your active Discord Live Flight Card message ID, confirmed posted Takeoff/Landing/Crash history (so updating mid-flight or in Single Persistent mode **never posts duplicates** in your channel), and auto-learned per-aircraft cruise speeds for accurate Takeoff ETAs. |
| **`flight-status.txt`** | *Not needed* | Automatically regenerated immediately from your live Pocket Pilots save. *(Only update your OBS Text source path if the new folder name changed.)* |
| **`config.backup-vX.json` / `config.pre-import-backup.json`** | *Not needed* | Old safety backups from previous upgrades/imports — safe to leave in the previous folder. |
| **Old `.exe` / `HOW-TO-UPDATE.txt`** | *Do not copy* | Replaced by the newer versions already inside the new release folder. |

> **Where Your Files Live:** In any normal writable folder (e.g., `Documents\PocketPilotWebhook\`), all files stay **100% self-contained right next to the `.exe`**. If placed in a read-only folder like `Program Files`, user files fall back to `%APPDATA%\Pocket Pilot Webhook\`.

---

## 🛡️ Safety, Privacy & Pocket Pilots ToS

This app is built to respect the official **[Pocket Pilots Terms](https://pilots.nimblebit.com/terms.html)** and **[NimbleBit Terms](https://nimblebit.com/terms/)**. Here is how it lines up with the exact sections of the Pocket Pilots Terms:

| Pocket Pilots Terms Section | What the Terms Say | How Pocket Pilot Webhook Complies |
| :--- | :--- | :--- |
| **[Your career](https://pilots.nimblebit.com/terms.html)** | Keep your sign-in, sync codes, and invite codes private. | **Never reads or shares private account data** — ignores `pid`, `acct`, sync codes, and invite codes. Only reads public flight display info (callsign, route, aircraft, phase, telemetry). |
| **[Play fair](https://pilots.nimblebit.com/terms.html)** | *"Don’t use bots, scripts or automation, exploit bugs, or interfere with the game’s servers."* / *"Never automate a career."* | **100% passive & read-only** — never sends input to the game, never automates flights or careers, never modifies `save.main.json`, and never connects to or interferes with NimbleBit's servers. |
| **[Our game](https://pilots.nimblebit.com/terms.html)** | *"Don’t copy, scrape, decompile or reverse-engineer"* NimbleBit's code, art, models, sounds, maps, or data. | **Zero game assets bundled or modified** — never patches game files, injects into memory, or redistributes any Pocket Pilots code, art, maps, or audio. Reads only your local `%APPDATA%\Pocket Pilots\flash\keep\save.main.json`. |

- **Direct Local-to-Discord Only:** Opens **zero local ports** and only communicates with the Discord Webhook URL(s) you paste in.
- **Keep `config.json` Private:** Never share your personal `config.json` publicly (it contains your Discord Webhook URLs and Discord User ID). Use **Export Without Webhooks** in **Guide & Features → Section 7** to share templates or settings safely with friends.
- **Official Terms Always Govern:** Always review the official **[Pocket Pilots Terms](https://pilots.nimblebit.com/terms.html)** and **[NimbleBit Terms](https://nimblebit.com/terms/)** yourself — NimbleBit has the final say on its rules and may update them at any time.

### 🔐 Verifying Your Download (VirusTotal & SHA-256)
Every release on [GitHub Releases](https://github.com/Fire0x/Pocket-Pilot-Webhook-Public/releases) includes **VirusTotal scan links** and **SHA-256 checksums** for both the `.zip` archive and the portable `.exe`.

To verify that your downloaded file matches the official release on Windows PowerShell:
```powershell
Get-FileHash .\Pocket-Pilot-Webhook-vX.Y.Z.zip -Algorithm SHA256
```
Compare the output hash against the **SHA-256 Checksums** listed on that release page (and check the linked VirusTotal scan report).

> **Note on Unsigned Portable `.exe` Scans:** Because this is a free, unsigned community Electron build, 1–3 small heuristic antivirus engines on VirusTotal may occasionally flag generic unsigned installers even when major engines (Microsoft Defender, Malwarebytes, Bitdefender, Kaspersky, ESET) report clean. Always verify the SHA-256 hash matches the release page.

---

## 💬 Releases, Feedback & Disclaimer

- **Downloads & Release Notes:** [GitHub Releases](https://github.com/Fire0x/Pocket-Pilot-Webhook-Public/releases)
- **Bug Reports & Feature Ideas:** [GitHub Issues](https://github.com/Fire0x/Pocket-Pilot-Webhook-Public/issues)

*Pocket Pilot Webhook is an unofficial, fan-made companion tool and is not affiliated with, endorsed by, or supported by NimbleBit.*
