# Grimoire of Insight

A desktop roster manager for World of Warcraft raid leaders. Track your team's gear, progression, and performance — all in one place.

---

## Features

- **Character Roster** — Add characters by name and realm, organized into named roster tabs
- **Gear Tracking** — Equipped item level (precise to two decimals), missing gems, and missing enchants flagged per character
- **Raid Progression** — Normal, Heroic, and Mythic boss kill counts pulled live from Blizzard's API
- **Mythic+ Rating** — Current season score via Raider.IO
- **Best Parse** — Best average performance from Warcraft Logs *(optional — requires WCL API credentials)*
- **Filtering & Sorting** — Filter by role, class, or issues (missing gems/enchants); sort by item level, Mythic+ rating, or name
- **Grid View** — Condensed view for at-a-glance roster checks
- **Updater** — Notifies you when a new version is available and updates in place
- **WoW Addon** — Companion addon ([Grimoire of Insight on CurseForge](https://www.curseforge.com)) lets you import characters directly from in-game with `/grim`

---

## Requirements

Grimoire of Insight pulls live data from Blizzard's Battle.net API. A free API client is required to use the app.

**Blizzard Battle.net API** *(required)*
1. Go to [develop.battle.net](https://develop.battle.net/access/clients) and log in
2. Create a new client — name it anything, set redirect URL to `http://localhost`
3. Copy the **Client ID** and **Client Secret** into Settings inside the app

**Warcraft Logs API** *(optional — enables Best Avg Parse column)*
1. Go to [warcraftlogs.com/api/clients](https://www.warcraftlogs.com/api/clients/)
2. Create a client and copy the credentials into Settings

Setup instructions are also available inside the app under **Settings → ? How to set up**.

---

## Installation

1. Download the latest `GrimoireOfInsight-vX.X.X.zip` from [Releases](https://github.com/ZulfeTakro/Grimoire-of-Insight/releases)
2. Extract the zip anywhere on your machine
3. Run **Grimoire of Insight.exe**
4. On first launch, open **Settings** and enter your API credentials

No installer required. The app is fully self-contained.

---

## WoW Addon

The companion addon lets you import characters into the app without typing names manually.

**Install:** Search *Grimoire of Insight* on CurseForge, or install via the CurseForge app.

**Usage:**
| Command | Action |
|---|---|
| `/grim` | Import your current target |
| `/grim p` | Import your full party |
| `/grim r` | Import all raid members (up to 40) |
| `/grim help` | Print command list to chat |

You can also right-click any player portrait and select **Send to Grimoire** from the menu.

---

## Updating

When a new version is available, a banner will appear at the top of the app. Click **Update & Restart** to download and apply the update automatically.

---

## License

MIT
