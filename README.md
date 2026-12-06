# Topstone — Next-Generation Hearthstone Deck Tracker & Live Meta Companion

<p align="center">
  <img src="assets/topstone_logo.png" alt="Topstone Logo" width="160" />
</p>

**Topstone** is a lightweight, **Zero-Overwolf / Memory-Injection-Free** Hearthstone deck tracker and companion app for Windows. It runs purely off Blizzard's official local game logs (`Power.log`, `Decks.log`, `LoadingScreen.log`) and includes a **Direct-to-Game Transparent HUD**, **Live Hourly Mulligan & Meta Stats**, **Collection & Arcane Dust Craft Advisor**, **Interactive Turn-by-Turn Replay Viewer**, and **OBS Streamer Studio**.

> ### ⬇️ Download Latest Version (`v1.3.6`)
> - **[Topstone-Setup-v1.3.6.exe](https://github.com/berkaymhc/Topstone-Releases/releases/latest)** — 1-Click Windows Installer (Recommended)
> - **[Topstone-v1.3.6-win64-portable.zip](https://github.com/berkaymhc/Topstone-Releases/releases/latest)** — Portable Windows x64 Archive
>
> *No Python, Overwolf, or extra launchers required. New Hearthstone cards, balance patches, live meta decks, and app updates sync automatically inside Topstone.*

---

## 🌟 Live Features

- **Direct-to-Game Transparent HUD:** Live Deck Tracker, **Live Hourly Matchup-Aware Mulligan Guide** (`Kept%` & `Impact +/-` on-card + sidebar), **Discover Assistant with Live Hover-to-Deck Synergy Previews**, Next-Turn Opponent Threat Warnings, and 5 built-in Desktop Themes.
- **Smart Opponent Hand Tracking:** Tracks The Coin (`🪙`), deterministically generated cards (e.g., *Arcane Missiles*, *Second Flame*, *The Coin*, *Eternal Firebolt*, *Torch*, *Miniaturize* tokens), overdrawn cards (actual revealed card with `OD` badge), and creator portraits with clear **`UNKNOWN CARD / Created by`** hover banners for hidden generated cards.
- **Live Meta Decks & Collection Craft Portal (`/stats`):** Browse live Standard, Wild, and Twist decks filtered by **Mode**, **Rank Bracket**, **Patch/Period**, **Class**, **Min Games**, **Min Winrate**, and **Missing Dust**; expand full 30-card lists, copy Hearthstone-named deck codes with 1 click, deep-scan all historical deck logs, quick-mark Standard Commons/Rares or full decks as owned, and import/export Collection JSON (HSReplay/Firestone compatible).
- **Interactive Replay Viewer (`/replays`):** Auto-records your last 100 matches with `1x/2x/4x` playback, turn scrubber, and JSON sharing.
- **Built-in OBS Streamer Studio (`/obs-studio`):** 5 transparent stream themes with live preview and 1-click Browser Source URL.
- **15 Battle.net Languages:** Automatic language detection across all 15 Hearthstone client locales.

---

## 🚀 Quick Start

1. Download **`Topstone-Setup-v1.3.6.exe`** from [Releases](https://github.com/berkaymhc/Topstone-Releases/releases/latest) and run it.
2. Launch **Topstone** from your Desktop or Start Menu — your Hearthstone folder, `log.config`, and language are configured automatically.
3. Access Settings, Stats/Meta/Craft, Replays, OBS Studio, and 1-click Updates from the Windows **System Tray** icon or the HUD header.

---

## 🛡️ Blizzard Terms of Service & Privacy
- **Zero memory reading / zero DLL injection** — never touches Hearthstone's process memory or game files.
- Reads only official local Hearthstone logs (`Power.log`, `Decks.log`, `LoadingScreen.log`).
- Anonymous community telemetry never collects BattleTags or local file paths and can be toggled ON/OFF anytime in `/stats`.

---

## 💬 Feedback & Bug Reports
Found a bug or have a feature request? Open an issue in the **[Issues](https://github.com/berkaymhc/Topstone-Releases/issues)** tab!

---

*Hearthstone is a registered trademark of Blizzard Entertainment, Inc. Topstone is an independent companion project.*
