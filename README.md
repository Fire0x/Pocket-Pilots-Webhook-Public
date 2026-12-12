# Pocket-Pilots-Webhook-Public
Unofficial mod Webhook for Pocket Pilots (Steam)

# Pocket Pilot Webhook (Electron Desktop App)

A **local, zero-port** Electron desktop app (runs purely inside Electron — opens no network ports) that reads Pocket Pilots' local `save.main.json` file (100% read-only & ToS-safe) and sends live flight updates to **Discord Webhooks** (1 or 2 channels) and **OBS Studio `.txt` overlays**.

## Untested
Linux / Apple version 

## Built-In Pages

- **Dashboard:** Live Flight Status (Route, Progress Bar, Airport Local & Your Local Departure/ETA times, Telemetry, Company, Mission, Career), OBS `.txt` Overlay settings (defaults to `.\flight-status.txt` next to the app), Pocket Pilots save path (defaults to `%APPDATA%\Pocket Pilots\flash\keep\save.main.json`), collapsible OBS placeholder chips, and Activity Log.
- **Discord Bots:** Configure 1 shared Webhook URL or 2 separate Webhook URLs (**Main Webhook URL** + optional **Live Card Webhook URL**), customize 1 shared Bot Name & Avatar Image or 2 distinct Bot Names & Avatar Images (works with either 1 or 2 webhooks!), pick your **Live Card Behavior Mode**, set your **Live Update Interval** (min 30s), choose Career Totals chips, and test Takeoff, Landing, and Live Card embeds independently.
- **Guide & Features:** Step-by-step Discord Webhook & Bot Avatar guide, Live Card mode comparisons, real **Live Visual Discord Mockups** (powered by your live/recent flight and current config), Career Totals & OBS placeholder tables, and ToS/privacy details.

## Live Card Modes (Recommended Order)

1. **`ephemeral` (Ephemeral Live Card — Recommended Default):** Posts a permanent Takeoff Alert on takeoff, shows a temporary Live Flight Card **after your Live Update Interval** (e.g., 60s), updates it while flying, then automatically deletes it on landing and posts the permanent **Completed Flight Summary**.
2. **`persistent` (Single Persistent Card — Requires 2 Separate Webhooks):** Posts permanent Takeoff & Completed Flight Summary alerts to your Main channel (`#flight-log`), while keeping 1 always-visible card in your Live channel (`#live-flight`) that switches between Airborne and Parked.
3. **`per-flight` (Per-Flight Living Card):** Posts 1 fresh Live Flight Card per flight, updates it in place while airborne, and turns that exact same message into the permanent **Completed Flight Summary** on landing.

## Custom Bot Names & Avatar Images

- **1 Identity (Simple):** Set **Main Bot Name** and **Main Bot Avatar Image URL** — all messages use that name and picture.
- **2 Identities (Works with 1 or 2 Webhooks):** Check **Use a different Name & Avatar for Live Flight Cards** to give Live Flight Cards a distinct name and avatar image, even inside a single channel with 1 webhook.
- **Direct `https://` Image Link Required:** Discord's Webhook API only accepts a direct `https://` image URL (`.png`, `.jpg`, `.webp`, or `.gif`) for bot avatars — it cannot read local `C:\...` file paths from your PC. Leave blank to use the webhook's default icon set in Discord.

## Quick Start

1. Double-click **`Pocket Pilot v1.X.X`**.
2. Open the **Discord Bots** tab, paste your **Main Webhook URL** (and optional **Live Card Webhook URL**), click **Save Settings**, and test with **Test Takeoff**, **Test Landing**, or **Test Live Card**.
3. Click **X** to minimize quietly to the Windows system tray. Right-click the tray icon → **Quit** to exit completely.

### Upgrading to a New Version
- **In-App (Easiest):** Go to **Guide & Features → Section 7 (Updating, Backing Up & Moving Your Config)** → click **Export Full Backup** on the old version → click **Import Old Config** on the new version.
- **Manual Copy:** Copy `config.json` (and optionally `runtime-state.json`) into the new version's folder right next to the new `.exe`.
- **Automatic Patch Migrations:** Older `config.json` files are automatically upgraded to the latest schema (`configVersion`) with new defaults backfilled and a safety backup (`config.backup-vX.json`) written before migrating.
- **Privacy:** Never share your personal `config.json` publicly (it contains your Discord Webhook URLs). Use **Export Without Webhooks** to share templates/settings safely.
# Pocket-Pilot-Discord-Webhook
