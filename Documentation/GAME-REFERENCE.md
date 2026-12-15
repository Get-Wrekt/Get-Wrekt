# Gloop Survival — Game Reference

**Source reviewed:** `index(3).html`, uploaded 15 December 2026  
**File size:** 125,441 bytes  
**Version indicated by source comment and in-game UI:** v1.4.0  
**Season:** Season 2 — Gloop Frostfall  
**Status:** Reference drafted from the uploaded source. Confirmed code behaviour is distinguished from older design notes where they conflict.

---

## 1. Game overview

Gloop Survival is a single-player, browser-based top-down survival shooter. The player survives timed waves of Gloops, collects coins, buys weapons and upgrades between waves, and submits personal-best scores to a Supabase leaderboard.

The game is currently delivered as one HTML file containing:
- HTML markup for the canvas and overlay.
- CSS for the game shell, menus, tutorial, shop and leaderboard.
- JavaScript for all game state, gameplay, rendering, UI and Supabase integration.

The game canvas is **1000 × 650**. The playable arena is bounded by `left: 25`, `top: 75`, `right: 975`, `bottom: 625`.

## 2. Start flow and menus

The current menu flow in the source is:

1. Home screen.
2. Tutorial (`HOW TO PLAY`).
3. Difficulty selection.
4. Map selection.
5. Run begins.

The home screen includes:
- Game title and season label.
- Play button.
- Version label.
- Changelog panel.
- Nickname input and leaderboard with difficulty tabs.

The map selection is generated from the `gameMaps` array.

## 3. Modes and wave timing

The `modes` object currently defines these modes:

| Mode | Wave duration |
|---|---:|
| Very Easy | 20 seconds |
| Easy | 15 seconds |
| Medium | 13 seconds |
| Hard | 9 seconds |
| Impossible | 3 seconds |
| Frostfall | 8 seconds |

Frostfall is a **game mode**, not merely a map. It has its own leaderboard category and boss health scaling. `Frostfall Snowfield` is separately defined as a **map**. Do not assume the Frostfall mode and Frostfall Snowfield are interchangeable.

Boss health scaling configuration:
- Very Easy: firstPercent 80, firstIncrement 50
- Easy: 90, 60
- Medium: 100, 80
- Hard: 120, 90
- Impossible: 150, 100
- Frostfall: 170, 110

The helper `getBossHealthPercent()` calculates boss health scaling from the boss number and selected mode.

## 4. Maps currently defined in source

The `gameMaps` array currently contains four maps:

| Map ID | Selection title | Description in source | Special behaviour visible in source |
|---|---|---|---|
| `OG Map` | OG MAP | Original arena | Standard green arena |
| `Meteorite Mayhem` | METEORITE MAYHEM | Meteorites target visible areas every 5 seconds | Warning zones, falling meteorites and impact damage |
| `Antarctic Whiteout` | ANTARCTIC WHITEOUT | Slippery movement and random 15-second blizzards | Movement slow, periodic blizzard and restricted visibility |
| `Frostfall Snowfield` | FROSTFALL SNOWFIELD | Seasonal winter arena with snowy ground and drifting snow | Snowfield visuals; current source also runs moving gas-cloud exposure logic under this map ID and needs confirmation |

### OG Map
- Original green arena background.
- Uses standard arena boundaries and gameplay systems.

### Meteorite Mayhem
- Meteorite schedule starts at 2 seconds after run reset.
- New warning zones are scheduled every 5 seconds.
- Warning zone radius is 150 pixels in the current source.
- Warning countdown is 3 seconds, followed by a short falling animation.
- Impact damages the player and enemies within the radius.
- Tanks receive enough impact damage to be defeated directly through the normal HP path.

### Antarctic Whiteout
- Player movement is reduced by a multiplier of 0.78.
- During an active blizzard, the movement multiplier is additionally reduced by 0.68.
- Blizzard duration is 15 seconds.
- After a blizzard, the next one is scheduled after a random interval of 25–60 seconds.
- Initial `blizzardNext` is randomized between 18 and 40 seconds.
- During the blizzard, the visible area is a lantern-like circle around the player.

### Frostfall Snowfield
- Uses a pale blue snowy visual palette and snow-related presentation.
- Current code has `gasClouds` created on every run reset and moves/damages within the `selectedMap === "Frostfall Snowfield"` update branch. This appears inconsistent with the map's winter description and must be reviewed before treating the map's mechanics as final.
- Do not silently remove or redesign this behaviour without a user-approved decision.

## 5. Frostfall seasonal mode

The home screen labels the current season `SEASON 2: GLOOP FROSTFALL`.

When `selectedMode === "Frostfall"`:
- The game uses its own wave duration and boss health scaling.
- Basic enemies are marked as Frostfall enemies in the source's enemy logic.
- Frostfall basic Gloops are drawn icy blue.
- They leave pale-blue ice slime patches.
- Player movement becomes low-traction while standing on an ice patch: acceleration is slower, momentum persists, and stopping/turning is less responsive.
- Presents replace normal cheese pickups.
- A normal present restores 50 health.
- A 2% rare Jack-in-the-box variant removes 30 health.

Important distinction: several seasonal behaviours are keyed to **selectedMode**, while some arena hazards are keyed to **selectedMap**. When adding seasonal content, inspect both conditions.

## 6. Pickups, coins and healing

### Coins
- Enemies award coins when defeated.
- Coins are collected during the run and spent in the between-wave shop.
- Run coins reset when a new run begins.
- The tutorial says coins are collected from defeated enemies.

### Cheese / presents
- Normal mode: cheese restores 30 health.
- Frostfall mode: presents replace cheese and restore 50 health.
- In Frostfall, a rare 2% present is a Jack-in-the-box that removes 30 health.

### Potions — current source behaviour
The current uploaded HTML does **not** implement enemy-dropped one-use potions. Instead, each run starts with two reusable abilities:
- H: restore player to full health; 50-second cooldown; only activates when below full health.
- M: increase coin magnetism for 2 seconds; 40-second cooldown.

The tutorial and HUD also describe these cooldown-based abilities. This differs from an earlier proposed design in which healing potions would be rare enemy drops. The uploaded file is the current code source, so use this implementation as the baseline unless the user explicitly requests a change.

## 7. Weapons

The player starts each run with the Pistol.

Weapons defined in the source:

| Weapon | Base damage | Base cooldown | Projectile speed | Pellets | Notes |
|---|---:|---:|---:|---:|---|
| Pistol | 40 | 0.24 s | 760 | 1 | Starting weapon |
| AK-47 | 18 | 0.10 s | 800 | 1 | Spread 0.08 |
| Shotgun | 20 | 0.50 s | 700 | 6 | Spread 0.28 |
| Sniper | 140 | 0.90 s | 1150 | 1 | High damage |
| Grenade Launcher | 65 | 0.72 s | 500 | 1 | Explosive weapon |
| Katana | 78 | 0.48 s | 0 | 1 | Melee slash |

Shop prices:
- AK-47: 150 coins
- Shotgun: 200 coins
- Sniper: 300 coins
- Grenade Launcher: 350 coins
- Katana: 450 coins

Weapon inventory supports two equipped slots. Left-click uses slot 1; right-click uses slot 2 if equipped. The player can own more weapons than are currently equipped.

Weapon upgrade milestones in the current code:
- Pistol: burn at level 3; explosive bullets at 5; burning explosions at 10; hypnotize at 15.
- Shotgun: burn at 3; explosive pellets at 5; burning explosions at 10; hypnotize at 15.
- Sniper: penetration at 3 and 5; burn at 10; hypnotize at 15.
- AK-47: penetration at 3; accuracy at 5; bullet leaning at 10; homing/swerve behaviour at 15.
- Grenade Launcher: larger blast at 3; freeze at 5; burn at 10; tripled radius at 15.
- Katana: reach at 3; width at 5; bonus nearby damage at 10; wide multi-enemy slash at 15.

The source has weapon level-based upgrades through the shop. Do not document run-based XP mastery as implemented: the uploaded source uses shop purchases and weapon levels, and a code audit should confirm whether any separate mastery XP implementation exists before promising it.

## 8. Enemies and bosses

Standard enemy types defined:
- Basic Gloop (`normal`)
- Rusher Gloop (`rusher`)
- Tank of Gloops (`tank`)
- Flame Gloop (`flame`)
- Ice Gloop (`ice`)
- Mother Gloop (`mother`)
- Merger Gloop (`merger`)

The source also defines many boss and Overcharged variants, including:
- Overlord, Rusher Overlord, Ice Overlord, Flame Overlord, Mother Overlord.
- Boss Overlord, Rusher Boss Overlord, Ice Boss Overlord, Flame Boss Overlord, Mother Boss Overlord.
- Rift Overlord.
- Overcharged, Rusher Overcharged, Ice Overcharged, Flame Overcharged, Poison Overcharged.
- Boss Basic/Rusher/Ice/Flame/Poison Overcharged.
- Final Boss Overcharged.

Boss wave schedule in the source:

| Wave | Boss type |
|---:|---|
| 10 | Overlord |
| 20 | Rusher Overlord |
| 30 | Ice Overlord |
| 40 | Flame Overlord |
| 50 | Mother Overlord |
| 60 | Boss Overlord |
| 70 | Rusher Boss Overlord |
| 80 | Ice Boss Overlord |
| 90 | Flame Boss Overlord |
| 100 | Mother Boss Overlord |
| 110 | Overcharged |
| 120 | Rusher Overcharged |
| 130 | Ice Overcharged |
| 140 | Flame Overcharged |
| 150 | Boss Basic Overcharged |
| 160 | Boss Rusher Overcharged |
| 170 | Boss Ice Overcharged |
| 180 | Boss Flame Overcharged |
| 190 | Boss Poison Overcharged |
| 200 | Final Boss Overcharged |

The wave preview and enemy spawning are generated by JavaScript functions. Bosses are selected through the `bossWaves` mapping.

## 9. Player stats, shop and upgrades

- Starting health: 120 HP.
- Starting movement speed: 260.
- Starting weapon: Pistol, level 1.
- Shop appears after waves are cleared.
- Coins are run-based and reset at the start of a new run.
- Shop offers general player upgrades and weapon purchases/upgrades.
- General upgrade categories visible in source include damage, fire rate, damage resistance, maximum health, healing and movement speed.
- Damage resistance is capped at 75% in the shop logic.
- New weapons become available on shop waves according to the shop's wave gating.

## 10. Controls

| Input | Action |
|---|---|
| WASD | Move |
| Arrow keys | Move |
| Mouse movement | Aim |
| Left mouse button | Primary weapon / slot 1 |
| Right mouse button | Secondary weapon / slot 2 |
| Spacebar | Dash |
| P | Pause / resume |
| H | Full-health potion ability |
| M | Temporary coin magnetism ability |

Dash:
- Duration: 0.20 seconds.
- Dash speed: 850.
- Cooldown: 20 seconds on most maps.
- Cooldown: 5 seconds on Meteorite Mayhem.

## 11. Leaderboard and Supabase

The current source:
- Loads Supabase JS v2 from jsDelivr.
- Creates a Supabase client from a project URL and publishable key.
- Stores the player's nickname in browser `localStorage` under `gloopSurvivalNickname`.
- Nickname is trimmed and limited to 20 characters.
- Reads from the `leaderboard` table.
- Selects `player_name`, `wave_difficulty`, `coins`, `waves`, `created_at`.
- Filters results by the selected difficulty tab.
- Sorts by waves descending, then coins descending, then newest record.
- Displays the top 10 records for the selected category.
- Submits scores by calling RPC `submit_player_best` with `p_player_name`, `p_wave_difficulty`, `p_coins`, and `p_waves`.
- The RPC is expected to preserve the player's personal best: more waves wins; coins break ties.

Leaderboard categories in the current source:
- Very Easy
- Easy
- Medium
- Hard
- Impossible
- Frostfall

The source contains a Supabase project URL and a publishable/anon-style key. Never replace this with a service-role or secret key. Do not reproduce credentials in documentation or commit secrets. A publishable/anon key is intended for client use but database security must be enforced with RLS and the database function's permissions/validation.

Expected table fields referenced by the client:
- `player_name`
- `wave_difficulty`
- `coins`
- `waves`
- `created_at`

The client also expects an RPC named `submit_player_best` with the four named arguments above.

## 12. Current source inconsistencies / verification notes

These are source observations, not assumed design decisions:

1. The file begins with `<!-- V1.4.0 -->` and the visible menu labels v1.4.0, but the HTML `<title>` still says `Gloop Survival v1.1.2`.
2. The changelog contains a dated line saying `November 15 (in 5 days)`. That appears stale relative to the file's 15 December 2026 upload date and should be corrected before release.
3. The map description for Frostfall Snowfield says snowy ground and drifting snow, but its update branch uses moving gas clouds and gas-exposure damage. Confirm whether this is intended, leftover Toxic Factory logic, or a map mechanic to replace.
4. The current file uses H/M cooldown abilities, not dropped healing-potion inventory items.
5. The current file uses shop weapon levels and milestone perks. Do not assume the earlier planned 20-level kill-XP mastery system is present.
6. The current file's seasonal mode and seasonal map are separate selectors. Frostfall mode effects and Frostfall Snowfield map effects may therefore be active independently.
7. This document records code-derived behaviour. It does not claim that all gameplay has been tested in a live browser or that the deployed Render site matches this uploaded file.

## 13. Source-of-truth rule

For future development, the newest confirmed working source file in the GitHub repository should be treated as the authoritative code. Project documentation describes the code and design but must be updated when the source changes. If documentation and code disagree, stop and resolve the discrepancy rather than silently assuming.
