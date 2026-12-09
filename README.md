# Topstone — Next-Generation Hearthstone Deck Tracker & Live Meta Companion

<p align="center">
  <img src="assets/topstone_logo.png" alt="Topstone Logo" width="160" />
</p>

**Topstone** is a lightweight, **Zero-Overwolf / Memory-Injection-Free** Hearthstone deck tracker and companion app for Windows. It runs purely off Blizzard's official local game logs (`Power.log`, `Decks.log`, `LoadingScreen.log`) and includes a **Direct-to-Game Transparent HUD**, **Interactive Opponent Secret Helper**, **Shatter Half Auto-Reveal**, **100% Local Rematch & Nemesis Alerts**, **Live Hourly Mulligan & Meta Stats**, **Collection & Arcane Dust Craft Advisor**, **Interactive Turn-by-Turn Replay Viewer**, and **OBS Streamer Studio**.

> ### ⬇️ Download Latest Version (`v1.4.4`)
> - **[Topstone-Setup-v1.4.4.exe](https://github.com/berkaymhc/Topstone-Releases/releases/latest)** — 1-Click Windows Installer (Recommended)
> - **[Topstone-v1.4.4-win64-portable.zip](https://github.com/berkaymhc/Topstone-Releases/releases/latest)** — Portable Windows x64 Archive
>
> *No Python, Overwolf, or extra launchers required. New Hearthstone cards, balance patches, live meta decks, and app updates sync automatically inside Topstone.*
>
> **Windows SmartScreen Note:** Because Topstone is an independent unsigned Windows app, Windows may show *"Windows protected your PC"* on first launch. Click **More info → Run anyway** to install. Topstone never reads game memory or modifies game files.

---

## 🌟 Live Features

- **Direct-to-Game Transparent HUD:** Live Deck Tracker (including *Typhoon*, *Tradeable*, *Plague/Bomb* deck shuffles with live draw `%`), **Live Hourly Matchup-Aware Mulligan Guide** (`Kept%` & `Impact +/-`), **Discover & 4-Slot Assemble ("Choose One Replacement") Assistant**, in-hand deck tutor glow, and 5 built-in Desktop Themes.
- **Interactive Opponent Secret Helper (`?` Badge):** Displays a compact class-colored `?` badge above the opponent's Secret zone. Hover to see remaining possible Secrets with trigger hints, hover any row for full Hearthstone card art, click to manually cross out, and watch candidates auto-eliminate in real time as you test spells, minions, attacks, and Hero Powers.
- **Smart Opponent Hand & Shatter Auto-Reveal:** Tracks *The Coin* (`🪙`), deterministically generated cards, overdrawn cards (`OD`), and **Shatter** pairs (`✦` crystal badge with probability pool). The moment your opponent plays the first half of a Shatter card, the remaining sibling half in their hand is **automatically revealed** with its real artwork and full card preview.
- **100% Local Rematch, Nemesis & Personal Scout Notes:** Remembers opponents you've faced strictly on your own PC (never uploaded). On a Rematch, displays your W-L record, last seen deck/class, key cards, and any personal note right inside the Opponent HUD; browse **Biggest Nemesis**, **Favorite Rival**, and paginated **Rivals / Match History** in `/stats`.
- **`CTRL`-Lock Pool Inspection:** Hover any Draw / Discover / Deathrattle / Resurrect pool (e.g., *Arrival of the Titans*, *Undeath Sentence*), hold **`CTRL`** to lock the list open, and hover any card row to inspect its full Hearthstone card art and text.
- **Live Meta Decks & Collection Craft Portal (`/stats`):** Browse live Standard, Wild, and Twist decks filtered by **Mode**, **Rank Bracket**, **Patch/Period**, **Class**, **Min Games**, **Min Winrate**, and **Missing Dust**; expand full 30-card lists, copy Hearthstone-named deck codes with 1 click, and import/export Collection JSON (HSReplay/Firestone compatible).
- **Interactive Replay Viewer (`/replays`):** Auto-records your last 100 matches with `1x/2x/4x` playback, turn scrubber, Going 1st vs Coin tracking, and JSON sharing.
- **Built-in OBS Streamer Studio (`/obs-studio`):** 5 transparent stream themes with live preview and 1-click Browser Source URL.
- **15 Battle.net Languages:** Automatic language detection across all 15 Hearthstone client locales.

---

## 🚀 Quick Start

1. Download **`Topstone-Setup-v1.4.4.exe`** from [Releases](https://github.com/berkaymhc/Topstone-Releases/releases/latest) and run it.
2. Launch **Topstone** from your Desktop or Start Menu — your Hearthstone folder, `log.config`, and language are configured automatically.
3. Access Settings, Stats/Meta/Craft, Replays, OBS Studio, and 1-click Updates from the Windows **System Tray** icon or the HUD header.

---

## 🛡️ Blizzard Terms of Service & Privacy
- **Zero memory reading / zero DLL injection** — never touches Hearthstone's process memory or game files.
- Reads only official local Hearthstone logs (`Power.log`, `Decks.log`, `LoadingScreen.log`).
- Anonymous community telemetry never collects BattleTags or local file paths and can be toggled ON/OFF anytime in `/stats`.

---

## 💬 Feedback & Bug Reports
Found a bug or have a feature request? Use the **Report / Feedback** button inside `/stats` or open an issue in the **[Issues](https://github.com/berkaymhc/Topstone-Releases/issues)** tab!

---

*Hearthstone is a registered trademark of Blizzard Entertainment, Inc. Topstone is an independent companion project.*
