# Gloop Survival — Technical Reference

**Source reviewed:** `index(3).html`, uploaded 15 December 2026  
**Current architecture:** Single-file HTML application with inline CSS and JavaScript  
**Canvas:** 1000 × 650  
**JavaScript wrapper:** An immediately invoked function expression (IIFE) with `"use strict"`.

---

## 1. High-level architecture

The complete game is currently inside one HTML file:

- `<style>` contains all CSS.
- `<main id="game-wrap">` contains the canvas, wave preview and overlay.
- Supabase JS v2 is loaded from jsDelivr.
- One inline `<script>` contains the game logic.
- The script is wrapped in an IIFE, so most variables and functions are private to that scope.

There are no separate game JavaScript modules in the uploaded version. Proposed files such as `maps.js`, `weapons.js` and `enemies.js` are future architecture only; they do not currently exist.

## 2. Main HTML elements

| Element / ID | Responsibility |
|---|---|
| `#game-wrap` | Positions the canvas and overlays |
| `#game` | Main 1000 × 650 drawing canvas |
| `#wave-preview` | Displays upcoming wave composition |
| `#overlay` | Full-canvas menu / modal overlay |
| `#panel` | Dynamic menu, tutorial, shop and game-over content |

The canvas uses the 2D rendering context (`canvas.getContext("2d")`).

## 3. CSS responsibilities

The inline stylesheet defines:
- Page and canvas layout.
- Overlay and panel appearance.
- Home screen columns.
- Leaderboard layout and responsive behaviour.
- Map selection grid.
- Tutorial cards.
- Shop and inventory layout.
- Upgrade cards.
- Changelog panel.
- Mobile breakpoints at 1000px and 560px.

When modifying UI, prefer the existing CSS classes and responsive rules. Avoid changing global `button`, `#panel`, or layout rules for a feature that only needs a local style.

## 4. JavaScript boot sequence

At the bottom of the script:
1. Event listeners are registered.
2. `showHomeScreen()` is called.
3. `requestAnimationFrame(frame)` starts the render/update loop.

The frame loop:
- Calculates elapsed time (`dt`), capped at 0.05 seconds.
- Calls `update(dt)`.
- Calls `draw()`.
- Requests the next animation frame.

The game loop continues while overlays are shown; gameplay update logic checks pause/game-over state.

## 5. Major state variables

The script keeps game state in variables inside the IIFE.

### Core state
- `selectedMode`, `selectedMap`, `waveDuration`
- `runCoins`, `wave`, `waveTimer`, `enemiesRemaining`
- `player`, `enemies`
- `paused`, `gameover`, `choosingUpgrade`
- `runWeapons`, `weaponLevels`
- `runDamageBonus`, `runFireRateBonus`, `runDamageResistance`

### Entity/effect collections
- `bullets`
- `enemyProjectiles`
- `slashEffects`
- `coins`
- `cheeses`
- `iceTrails`
- `visualEffects`
- `meteoriteWarnings`
- `gasClouds`

### Map-specific timers/state
- `meteoriteSchedule`
- `blizzardTimer`, `blizzardActive`, `blizzardNext`
- `gasExposureTick`
- `iceSlipCooldown`

### Input state
- `keys` is a `Set`.
- `mouse` stores canvas-relative x/y and two mouse-button states.
- `cooldowns` stores weapon firing cooldowns.

## 6. Configuration objects

Important data/configuration objects:
- `modes`: wave duration by difficulty.
- `gameMaps`: map IDs, display titles, descriptions and seasonal flag.
- `bossHealthScaling`: boss HP scaling per mode.
- `weapons`: base weapon stats.
- `gunPrices`: shop purchase prices.
- `weaponMilestones`: perk descriptions by weapon level.
- `enemyTypes`: enemy base size, HP, speed, contact damage, reward and colour.
- `bossWaves`: mapping from milestone wave number to boss type.
- `enemyNames`: display names for enemy type keys.

When adding a map, first inspect all uses of `selectedMap` and `gameMaps`. Adding an entry to `gameMaps` alone will make it selectable but will not implement the map's visual or gameplay behaviour.

## 7. UI and navigation functions

Key functions identified in the source:
- `showOverlay(html)`: injects dynamic HTML into the panel and displays the overlay.
- `hideOverlay()`: hides the overlay.
- `escapeHtml(value)`: escapes text before insertion into HTML.
- `showHomeScreen()`: builds home screen, wires nickname and leaderboard controls.
- `showTutorial()`: builds the tutorial and wires Back / Continue.
- `showModeSelect()`: renders difficulty buttons and updates `selectedMode`.
- `showMapSelect()`: renders buttons from `gameMaps` and updates `selectedMap`.
- Shop and game-over UI are also built dynamically in `panel`.

The menus use template literals and then attach `.onclick` handlers to elements found inside `panel`.

## 8. Gameplay functions and flow

Key gameplay responsibilities:
- Wave preview generation: `makeWavePreview()` and related preview helpers.
- Wave setup: `startWave()`.
- Run initialization: `resetGame()`.
- Enemy creation: `spawn()` (inspect current implementation before changing).
- Enemy scaling: `scaleEnemyForWave()`.
- Defeat handling and rewards: `killEnemy()` and related helpers.
- Shop construction and upgrade actions: shop UI builder, weapon purchase and upgrade functions.
- Simulation: `update(dt)`.
- Rendering: `draw()`.
- Main animation: `frame(timestamp)`.

When modifying these systems, search for all call sites before changing function signatures or state shapes.

## 9. Map-specific implementation locations

Map support is currently distributed across several parts of the single script:

### A. Map selection
- `gameMaps` defines the selectable maps.
- `showMapSelect()` builds the map buttons.
- The map button handler sets `selectedMap` before starting the run.

### B. Run reset
`resetGame()` resets shared gameplay arrays and timers, including:
- `meteoriteSchedule`, `meteoriteWarnings`
- Blizzard state and timers
- `gasClouds` (currently initialized with five moving clouds on each run)
- `iceTrails`

The reset logic should initialize only the state required for the chosen map, or at least ensure inactive map state cannot leak into another map.

### C. Simulation / environment
`update(dt)` contains map-specific branches:
- `selectedMap === "Meteorite Mayhem"`: warning schedule, falling sequence, impact damage.
- `selectedMap === "Antarctic Whiteout"`: blizzard timing and movement/visibility effects.
- `selectedMap === "Frostfall Snowfield"`: moving gas cloud and gas exposure logic in the current source.
- Frostfall ice/sliding behaviour also depends on `selectedMode === "Frostfall"`.

### D. Rendering
`draw()` chooses the arena background based on selected map/mode, draws grid and environmental decoration, and renders map hazards such as:
- Meteorite warning circles and falling meteorites.
- Blizzard visibility overlay.
- Ice trails.
- Gas clouds (inspect exact render branch before editing).
- Coins, cheese/presents, bullets, projectiles, enemies and player.

### E. Movement and collision
Player movement checks whether the player is on an ice patch when `selectedMode === "Frostfall"`. The low-traction movement code is inside `update(dt)`.
Map hazards may apply damage through shared damage helpers such as `takePlayerDamage()`.
Enemy/environment collision and damage should be inspected before adding a new hazard; do not create a parallel damage system without a reason.

## 10. Recommended safe map implementation pattern

For the current single-file architecture:

1. Add the map metadata to `gameMaps`.
2. Search every occurrence of `selectedMap` and identify relevant selection, reset, update, draw, movement and collision branches.
3. Define any map-specific state clearly.
4. Initialize/reset that state in `resetGame()`.
5. Add environment simulation to `update(dt)` using `dt` so behaviour is frame-rate independent.
6. Add visual rendering to `draw()`.
7. Reuse shared helpers for damage, effects, boundaries and collision where appropriate.
8. Ensure the new map's state is inactive on other maps.
9. Test the new map and regression-test every existing map.
10. Update the game and technical reference documents.

Do not assume there is one isolated “map file” today. Map logic is interleaved with the main game loop.

## 11. Input and controls implementation

Event listeners are attached to:
- `document` for keydown / keyup.
- `canvas` for mouse movement and mousedown.
- `window` for mouseup.
- `canvas` for context-menu suppression.

Keyboard input is stored in the `keys` set. Mouse position is converted from browser coordinates to canvas coordinates using the canvas bounding rectangle.

Current controls:
- WASD / arrow keys: movement.
- Left mouse: primary weapon.
- Right mouse: secondary weapon.
- Space: dash.
- P: pause.
- H: full-health ability.
- M: temporary coin magnetism.

## 12. Supabase integration

Supabase JS v2 is loaded externally. The client is initialized near the top of the IIFE.

Client functions:
- `getSavedNickname()`
- `saveNickname(value)`
- `updateLeaderboardDifficultyTabs()`
- `loadLeaderboard()`
- `submitRunScore()`

Read path:
- Table: `leaderboard`
- Selected columns: `player_name, wave_difficulty, coins, waves, created_at`
- Client-side filter: selected difficulty.
- Sort: waves descending, then coins descending, then created_at newest.
- Display: top 10.

Write path:
- RPC: `submit_player_best`
- Arguments: `p_player_name`, `p_wave_difficulty`, `p_coins`, `p_waves`.

Do not change the table schema or RPC arguments without coordinating with the Supabase database function. Do not put service-role credentials in client-side HTML.

## 13. Known technical cleanup items

1. `<title>` still reads `Gloop Survival v1.1.2` while the visible version is v1.4.0.
2. Changelog contains a stale relative-date statement about November 15.
3. Frostfall Snowfield is described as a winter map, but its update branch currently uses `gasClouds` and gas exposure. Confirm intended behaviour.
4. Gas cloud state is initialized during every `resetGame()` even when another map is selected. Consider initializing it only when needed.
5. The source uses a monolithic single-file structure; there are no independent map/enemy/weapon modules yet.
6. The current file has not been validated here by running a full browser gameplay session or checking the live Render deployment.

## 14. Future modularization plan — not yet implemented

Potential future structure:

```text
Get-Wrekt/
  index.html
  css/
    style.css
  js/
    main.js
    config/
      modes.js
      maps.js
      weapons.js
      enemies.js
    systems/
      input.js
      waves.js
      combat.js
      collisions.js
      pickups.js
      shop.js
      leaderboard.js
      rendering.js
  docs/
    GAME-REFERENCE.md
    TECHNICAL-REFERENCE.md
    DEVELOPMENT-LOG.md
```

This is a target architecture, not a description of the uploaded file. Do not begin moving code into these files as part of an ordinary map feature. First create a separate refactoring task, back up the working version, identify dependencies, and test each migration step.

## 15. Safe editing contract for ChatGPT

Before editing:
- Confirm the exact source filename and version.
- Inspect the relevant code and all dependencies.
- Explain the intended change and files/sections affected.
- Identify risks and regression tests.

While editing:
- Keep changes scoped.
- Preserve unrelated gameplay and UI.
- Reuse existing systems.
- Avoid unrelated formatting or cleanup.

After editing:
- Provide the complete updated file(s), not huge copy/paste fragments, when a complete file is required.
- List the exact changes.
- State what was and was not tested.
- Provide a regression checklist.
- Update documentation only after the implementation outcome is known.
