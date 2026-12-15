# Gloop Survival — Development Log

**Current source baseline:** v1.4.0 — Season 2: Gloop Frostfall  
**Latest file reviewed:** `index(3).html` (uploaded 15 December 2026)  
**Project status:** Documentation baseline created; source audit items need confirmation.

---

## 1. Current baseline

The uploaded source identifies itself as v1.4.0 through its opening comment and the in-game menu/version label. It includes:
- Home screen with leaderboard and changelog.
- Tutorial, difficulty selection and map selection.
- Six modes: Very Easy, Easy, Medium, Hard, Impossible and Frostfall.
- Four selectable maps: OG Map, Meteorite Mayhem, Antarctic Whiteout and Frostfall Snowfield.
- Wave-based enemy spawning and boss waves through wave 200.
- Six weapons: Pistol, AK-47, Shotgun, Sniper, Grenade Launcher and Katana.
- Between-wave shop, weapon inventory and upgrades.
- Coins, cheese/presents, H and M abilities.
- Supabase leaderboard read and personal-best submission.

This is a source-code baseline, not proof that the uploaded file exactly matches the live Render deployment.

## 2. Current maps

| Map | Current source status |
|---|---|
| OG Map | Implemented |
| Meteorite Mayhem | Implemented; meteor warning and impact cycle |
| Antarctic Whiteout | Implemented; movement slow and blizzards |
| Frostfall Snowfield | Implemented; winter visuals; gas-cloud behaviour in source needs confirmation |

## 3. Current modes

| Mode | Wave duration |
|---|---:|
| Very Easy | 20 seconds |
| Easy | 15 seconds |
| Medium | 13 seconds |
| Hard | 9 seconds |
| Impossible | 3 seconds |
| Frostfall | 8 seconds |

Frostfall is a separate mode/category from Frostfall Snowfield, which is a map.

## 4. Current weapons

| Weapon | Base damage | Base cooldown | Purchase price |
|---|---:|---:|---:|
| Pistol | 40 | 0.24 s | Starting weapon |
| AK-47 | 18 | 0.10 s | 150 |
| Shotgun | 20 | 0.50 s | 200 |
| Sniper | 140 | 0.90 s | 300 |
| Grenade Launcher | 65 | 0.72 s | 350 |
| Katana | 78 | 0.48 s | 450 |

The source currently implements shop-based weapon levels and milestone perks. A separate 20-level kill-XP mastery system should not be marked as implemented unless it is found in a later source file.

## 5. Boss wave schedule

| Wave | Boss |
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

## 6. Controls

- WASD / arrow keys: move.
- Mouse: aim.
- Left-click: primary weapon.
- Right-click: secondary weapon.
- Space: dash (20-second cooldown generally; 5 seconds on Meteorite Mayhem).
- P: pause.
- H: full-health ability (50-second cooldown).
- M: coin magnetism boost (2 seconds active; 40-second cooldown).

## 7. Supabase integration

The client expects:
- Table `leaderboard`.
- Columns `player_name`, `wave_difficulty`, `coins`, `waves`, `created_at`.
- RPC `submit_player_best`.
- RPC arguments `p_player_name`, `p_wave_difficulty`, `p_coins`, `p_waves`.

Ranking is by waves descending, then coins descending, then newest record. The page displays the top 10 records in the selected difficulty category. Nickname is stored locally and limited to 20 characters.

Do not put a Supabase service-role key in the browser source.

---

## 8. Source audit / decisions required

These items should be reviewed before the next public release. They are not automatically bugs; some may be intentional.

### AUDIT-001 — HTML title version mismatch
- **Observation:** Opening comment and visible UI say v1.4.0; document `<title>` says v1.1.2.
- **Suggested action:** Update the browser-tab title to v1.4.0 when preparing the next release.
- **Status:** Open.

### AUDIT-002 — Stale changelog date
- **Observation:** Changelog says “November 15 (in 5 days)” even though this file was uploaded on 15 December 2026.
- **Suggested action:** Remove or correct the dated statement.
- **Status:** Open.

### AUDIT-003 — Frostfall Snowfield gas-cloud behaviour
- **Observation:** The map description and changelog describe a winter snowfield, but the current map update branch runs moving gas clouds and gas exposure damage.
- **Suggested action:** Confirm whether this is intended, leftover Toxic Factory behaviour, or should be replaced by an explicitly approved winter mechanic.
- **Status:** Needs user decision.

### AUDIT-004 — Potion design differs from earlier plan
- **Observation:** Current source grants H and M cooldown abilities at run start. It does not implement an inventory item called `1x healing potion` or enemy-drop healing potions.
- **Suggested action:** Treat current code as baseline; decide separately whether to restore the previously discussed drop-based potion design.
- **Status:** Needs user decision.

### AUDIT-005 — Weapon mastery status
- **Observation:** Current source includes weapon levels and shop upgrades with milestone perks. Do not assume the planned 20-level kill-XP mastery system is present.
- **Suggested action:** Audit the entire source for mastery XP before recording it as implemented.
- **Status:** Open.

### AUDIT-006 — Seasonal mode and map are separate
- **Observation:** Frostfall mode logic is keyed to `selectedMode`; Frostfall Snowfield map logic is keyed to `selectedMap`.
- **Suggested action:** Preserve this distinction when designing map-only or mode-only features.
- **Status:** Important design constraint.

---

## 9. Known bugs

No gameplay bug has been independently reproduced during this documentation review. The audit items above are source inconsistencies or design questions, not confirmed runtime bugs.

Add bugs here only when they are:
1. Reproduced in a specific version.
2. Described with steps to reproduce.
3. Marked with expected and actual behaviour.
4. Linked to the fix commit or release when resolved.

Suggested bug entry format:

```text
BUG-### — Short title
Version:
Severity:
Steps to reproduce:
Expected:
Actual:
Status: Open / In progress / Fixed
Fix commit:
```

## 10. Development task template

Use this template for every feature:

```text
FEATURE-### — Feature name
Status: Planned / Inspecting / Approved / In progress / Testing / Done

Goal:
Player-visible behaviour:
Existing systems to reuse:
Files/sections expected to change:
Systems that must not change:
Acceptance criteria:
Regression tests:
Implementation notes:
Commit / pull request:
Release:
```

## 11. Release checklist

Before merging a feature into `main`:
- [ ] Confirm the intended source branch and starting commit.
- [ ] Keep a known-good backup.
- [ ] Review the complete diff in GitHub Desktop.
- [ ] Check browser console for JavaScript errors.
- [ ] Test the new feature in the game.
- [ ] Test all existing maps.
- [ ] Test enemy spawning and wave progression.
- [ ] Test weapons and shop.
- [ ] Test health, pickups and coins.
- [ ] Test leaderboard read and score submission on a hosted test deployment.
- [ ] Confirm no unrelated features were removed.
- [ ] Update Game Reference and Technical Reference if behaviour or architecture changed.
- [ ] Update this log and changelog.
- [ ] Merge only after the tests pass.
- [ ] Confirm Render deploys from the intended production branch.

## 12. Handover note

**Current task:** Establish a reliable documentation and version-control workflow around the uploaded v1.4.0 HTML source.

**Next recommended actions:**
1. Confirm this file is the latest working build and whether it matches the deployed Render version.
2. Resolve or explicitly defer AUDIT-001 through AUDIT-006.
3. Set up GitHub Desktop and a clean `main` baseline.
4. Choose one small new feature and develop it on a feature branch.
5. Consider modularizing the single HTML file only as a separate, carefully tested refactoring project.
