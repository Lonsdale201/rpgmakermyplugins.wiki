# Gamemory

**Version:** 1.1  
**Author:** INteractiveRPG  
**Platform:** RPG Maker MV (Core 1.4.1+)

Persistent memory system that automatically tracks map visits, battle statistics, and damage throughout the game. All data survives save/load cycles.

---

## Table of Contents

- [How to Use](#how-to-use)
- [Plugin Parameters](#plugin-parameters)
- [What Gets Tracked Automatically](#what-gets-tracked-automatically)
- [Plugin Commands](#plugin-commands)
  - [Map Commands](#map-commands)
  - [Battle Stat Commands](#battle-stat-commands)
  - [Logging Commands](#logging-commands)
- [Script Calls](#script-calls)
  - [Map Functions](#map-functions)
  - [Enemy Functions](#enemy-functions)
  - [Troop Functions](#troop-functions)
  - [Global Totals](#global-totals)
  - [Damage Tracking](#damage-tracking)
  - [Full Snapshot](#full-snapshot)
  - [Utility](#utility)
- [Using in Conditional Branches](#using-in-conditional-branches)
- [Debug Window](#debug-window)
- [Developer API](#developer-api)
  - [Global Object](#global-object)
  - [Internal Data Structure](#internal-data-structure)
  - [Hooks (What the Plugin Overrides)](#hooks-what-the-plugin-overrides)
  - [Save/Load Integration](#saveload-integration)
  - [Extending Gamemory](#extending-gamemory)
- [Compatibility Notes](#compatibility-notes)

---

## How to Use

### Installation

1. Copy `Gamemory.js` into your project's `js/plugins/` folder.
2. Open RPG Maker MV, go to **Tools > Plugin Manager**.
3. Add **Gamemory** to your plugin list. The filename must be exactly `Gamemory.js`.
4. Configure the parameters as needed (see below).

### Quick Start

Once activated, Gamemory starts working **immediately with zero configuration**:

- Every time the player enters a map, the visit is counted.
- Every time an enemy dies in battle, the kill is recorded (per enemy type and per map).
- Every battle encounter, win, and loss is tracked per troop.
- Every Game Over is counted.
- All damage dealt to enemies and taken from enemies is recorded (with element type breakdown).

You don't need to set up any events for the tracking to work. To **use** the tracked data, you have two options:

**Option A: Plugin Commands** (no scripting needed)  
Use these in the Event Editor's "Plugin Command" field to read stats into Switches and Variables.

**Option B: Script Calls**  
Use these in Conditional Branches (Script tab), or in Script event commands, for more flexibility.

Both approaches are documented in full below.

---

## Plugin Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| **Enable log to console** | Boolean | `true` | Prints `[Gamemory]` messages to the browser/dev console (F8). Useful for debugging. |
| **Enable Debug Window** | Boolean | `false` | Enables an in-game debug overlay that displays all tracked stats. |
| **Debug Hotkey** | String | `C` | The key that opens the debug window. Can be a letter (e.g. `C`) or a numeric keycode (e.g. `67`). |

---

## What Gets Tracked Automatically

All of the following happens **without any setup** -- the plugin hooks into RPG Maker's core systems and records data as the game runs.

| Event | What's Recorded | When |
|---|---|---|
| Player enters a map | Map visit count +1 | On `Game_Map.setup()` (every map load, including the starting map on New Game) |
| Battle begins | Troop encounter count +1 | On `BattleManager.setup()` |
| Enemy dies | Enemy kill count +1 (globally and per-map) | On `Game_Enemy.die()` -- counts each individual death (3 goblins in one fight = 3 kills) |
| Battle won (result=0) | Troop win +1, total victories +1 | On `BattleManager.endBattle()` |
| Battle lost (result=2) | Troop loss +1 | On `BattleManager.endBattle()` |
| Game Over screen | Total game overs +1 | On `Scene_Gameover.start()` |
| Actor damages enemy | Damage dealt recorded (total + per element type) | On `Game_Action.executeDamage()` |
| Enemy damages actor | Damage taken recorded (total + per element type) | On `Game_Action.executeDamage()` |

> **Note:** Escaping from battle (result=1) does **not** count as a win or a loss.

> **Note:** Loading a save does **not** double-count the map the player is currently on.

---

## Plugin Commands

Use these in **Event Editor > Plugin Command** (third tab, page 3). All commands start with `GAMEMORY` followed by the subcommand.

Where `<mapId>` is expected, you can write `CURRENT` to use the player's current map.

### Map Commands

**Check if a map was visited (result to a Switch):**
```
GAMEMORY CHECK_VISITED <mapId|CURRENT> <switchId>
```
Sets the specified Switch to ON if the map was visited, OFF otherwise.

*Example: Was map 5 ever visited? Store in Switch 10:*
```
GAMEMORY CHECK_VISITED 5 10
```

---

**Get map visit count (result to a Variable):**
```
GAMEMORY GET_COUNT <mapId|CURRENT> <variableId>
```
Stores the number of times the map was visited into the specified Variable.

*Example: How many times was the current map visited? Store in Variable 3:*
```
GAMEMORY GET_COUNT CURRENT 3
```

---

**Manually mark a map as visited:**
```
GAMEMORY MARK_VISITED <mapId|CURRENT>
```
Adds +1 to the visit counter of the specified map (even if the player hasn't physically been there).

---

**Reset a map's visit counter:**
```
GAMEMORY RESET_MAP <mapId|CURRENT>
```
Sets the visit count for the specified map back to 0.

---

### Battle Stat Commands

All of these store a numeric result into the specified Variable.

**Enemy kill count:**
```
GAMEMORY ENEMY_KILLS <enemyId> <variableId>
```
*Example: How many Slimes (enemy #1) were killed? Store in Variable 5:*
```
GAMEMORY ENEMY_KILLS 1 5
```

---

**Troop encounter count:**
```
GAMEMORY TROOP_ENCOUNTERS <troopId> <variableId>
```

**Troop win count:**
```
GAMEMORY TROOP_WINS <troopId> <variableId>
```

**Troop loss count:**
```
GAMEMORY TROOP_LOSSES <troopId> <variableId>
```

---

**Global totals:**
```
GAMEMORY TOTAL_VICTORIES <variableId>
GAMEMORY TOTAL_GAMEOVERS <variableId>
GAMEMORY TOTAL_MONSTER_KILLS <variableId>
```

*Example: Store total victories in Variable 20:*
```
GAMEMORY TOTAL_VICTORIES 20
```

---

### Logging Commands

These write to the browser console (F8) -- useful during development.

```
GAMEMORY LOG_BATTLE
```
Logs the current troop's encounter/win/loss stats.

```
GAMEMORY LOG_ALL
```
Dumps all Gamemory data (maps + battle stats) as JSON.

---

## Script Calls

These can be used in **Event Editor > Script** commands, **Conditional Branch > Script** tab, or from other plugins.

All functions are available on the global `Gamemory` object.

### Map Functions

```js
Gamemory.hasVisited(mapId)        // Returns true/false
Gamemory.getVisitCount(mapId)     // Returns number (0 if never visited)
Gamemory.markVisited(mapId)       // Manually add a visit, returns new count
Gamemory.visitedMaps()            // Returns array of all visited map IDs [1, 3, 7, ...]
Gamemory.resetMap(mapId)          // Reset a map's counter to 0
Gamemory.getAll()                 // Returns { mapId: visitCount, ... } for all maps
```

### Enemy Functions

```js
Gamemory.getEnemyKillCount(enemyId)                  // Total kills for this enemy type
Gamemory.getEnemyKillCountForMap(enemyId, mapId)      // Kills of this enemy on a specific map
Gamemory.getEnemyKillMaps(enemyId)                    // Returns { mapId: killCount, ... }
Gamemory.markEnemyDefeated(enemyId)                   // Manually register a kill (uses current map)
Gamemory.markEnemyDefeated(enemyId, mapId)            // Manually register a kill on a specific map
```

### Troop Functions

```js
Gamemory.getTroopEncounterCount(troopId)    // How many times this troop was encountered
Gamemory.getTroopWinCount(troopId)          // How many times the player won against this troop
Gamemory.getTroopLossCount(troopId)         // How many times the player lost to this troop
Gamemory.markBattleEncounter(troopId)       // Manually register an encounter
Gamemory.markBattleWin(troopId)             // Manually register a win
Gamemory.markBattleLoss(troopId)            // Manually register a loss
```

### Global Totals

```js
Gamemory.getTotalVictories()          // Total battles won (across all troops)
Gamemory.getTotalGameOvers()          // Total Game Over screens shown
Gamemory.getTotalMonstersDefeated()   // Total individual enemy kills
Gamemory.markGameOver()               // Manually register a Game Over
```

### Damage Tracking

```js
Gamemory.getTotalDamageDealt()              // All HP damage dealt to enemies
Gamemory.getTotalDamageTaken()              // All HP damage taken from enemies
Gamemory.getDamageDealtForType(elementId)   // Damage dealt with a specific element
Gamemory.getDamageTakenForType(elementId)   // Damage taken from a specific element
Gamemory.getDamageDealtTypeMap()            // Returns { elementId: totalDamage, ... }
Gamemory.getDamageTakenTypeMap()            // Returns { elementId: totalDamage, ... }
Gamemory.recordDamageDealt(amount, typeId)  // Manually record damage dealt
Gamemory.recordDamageTaken(amount, typeId)  // Manually record damage taken
```

> **Element IDs** correspond to your database's Element types (System tab). For example, if element #1 is Physical and #2 is Fire, then `Gamemory.getDamageDealtForType(2)` returns all fire damage dealt.

### Full Snapshot

```js
Gamemory.getBattleStats()
```

Returns a single object containing all battle data at once:

```js
{
  enemyKills:        { "1": 15, "3": 7 },           // enemyId -> kill count
  enemyKillsByMap:   { "1": { "2": 10, "5": 5 } },  // enemyId -> { mapId -> kills }
  troopEncounters:   { "1": 20 },                    // troopId -> encounter count
  troopWins:         { "1": 18 },                    // troopId -> win count
  troopLosses:       { "1": 2 },                     // troopId -> loss count
  totalVictories:    18,
  totalGameOvers:    2,
  totalMonsterKills: 22,
  totalDamageDealt:  54300,
  totalDamageTaken:  12750,
  damageDealtByType: { "1": 30000, "2": 24300 },     // elementId -> damage
  damageTakenByType: { "1": 10000, "3": 2750 }       // elementId -> damage
}
```

### Utility

```js
Gamemory.clear()    // WARNING: Deletes ALL Gamemory data (maps, battles, damage -- everything)
```

---

## Using in Conditional Branches

In the Event Editor, create a **Conditional Branch** and select the **Script** tab. You can write any expression that returns `true` or `false`.

**Has the player visited map 5?**
```js
Gamemory.hasVisited(5)
```

**Has the player killed at least 10 of enemy #3?**
```js
Gamemory.getEnemyKillCount(3) >= 10
```

**Has the player visited the current map at least 5 times?**
```js
Gamemory.getVisitCount($gameMap.mapId()) >= 5
```

**Has the player won at least half the battles against troop #2?**
```js
Gamemory.getTroopWinCount(2) / Math.max(1, Gamemory.getTroopEncounterCount(2)) >= 0.5
```

**Has the player never lost to troop #4?**
```js
Gamemory.getTroopLossCount(4) === 0
```

**Has the player dealt more than 10000 fire damage (element #2)?**
```js
Gamemory.getDamageDealtForType(2) > 10000
```

**Has the player explored at least 20 different maps?**
```js
Gamemory.visitedMaps().length >= 20
```

---

## Debug Window

The debug window is a built-in overlay that lets you inspect all tracked data during playtesting.

### Enabling

In Plugin Manager, set:
- **Enable Debug Window** = ON
- **Debug Hotkey** = your preferred key (default: `C`)

### Opening

Press the hotkey while on the **map screen** or during a **battle**. Press the same hotkey again (or ESC) to close.

### Navigation

| Key | Action |
|---|---|
| Up / Down | Select items in the list |
| PgUp / PgDn | Switch between main categories (works directly from the list) |
| Enter | Confirm category selection |
| ESC | Go back / close |

### Categories

| Category | Contents |
|---|---|
| **Maps** | All visited maps with visit counts |
| **Enemies** | Has subcategories: **Enemies** (kill counts with per-map breakdown), **Troops** (encounter/win/loss with win rate), **Battles** (reserved) |
| **Totals** | Summary stats: total battles, victories, game overs, monster kills, damage dealt/taken, unique maps, total visits |

The right-side **detail panel** shows extended information for the selected item (e.g., per-map kill breakdown for enemies, win rate percentages for troops).

---

## Developer API

This section is for plugin developers who want to integrate with or extend Gamemory.

### Global Object

Gamemory exposes its public interface on `window.Gamemory`. All functions listed in the [Script Calls](#script-calls) section are available for other plugins to use at any time.

The underlying game data object is `window.$gameGamemory` (an instance of `Game_Gamemory`). While you can access this directly, using the `Gamemory.*` proxy functions is preferred because they include null-safety checks.

```js
// Preferred (safe)
Gamemory.getEnemyKillCount(3)

// Direct access (only when $gameGamemory exists)
$gameGamemory.getEnemyKillCount(3)
```

### Internal Data Structure

The `$gameGamemory` object stores its data in these internal fields:

```
Field                   Type                          Description
─────────────────────────────────────────────────────────────────────
_mapVisits              { [mapId]: count }            Map visit counters
_enemyKills             { [enemyId]: count }          Total kill count per enemy
_enemyKillsByMap        { [enemyId]: { [mapId]: n } } Kill count per enemy per map
_troopEncounters        { [troopId]: count }          Encounters per troop
_troopWins              { [troopId]: count }          Wins per troop
_troopLosses            { [troopId]: count }          Losses per troop
_totalVictories         number                        Sum of all battle wins
_totalGameOvers         number                        Sum of all game overs
_totalMonsterKills      number                        Sum of all individual enemy kills
_totalDamageDealt       number                        Sum of all HP damage dealt
_totalDamageTaken       number                        Sum of all HP damage taken
_damageDealtByType      { [elementId]: total }        Damage dealt per element
_damageTakenByType      { [elementId]: total }        Damage taken per element
```

All IDs are stored as string keys internally but are accepted as numbers in every public function.

### Hooks (What the Plugin Overrides)

Gamemory uses the standard RPG Maker MV alias pattern to hook into core functions. It does **not** replace any function entirely -- it always calls the original.

| Core Function | What Gamemory Does |
|---|---|
| `DataManager.createGameObjects` | Creates the `$gameGamemory` instance |
| `DataManager.makeSaveContents` | Adds `$gameGamemory` to save data |
| `DataManager.extractSaveContents` | Restores `$gameGamemory` from save data (with legacy compatibility) |
| `Game_Map.prototype.setup` | Calls `markVisited(mapId)` on every map load |
| `BattleManager.setup` | Calls `markBattleEncounter(troopId)` |
| `Game_Enemy.prototype.die` | Calls `markEnemyDefeated(enemyId, mapId)` |
| `BattleManager.endBattle` | Calls `markBattleWin` or `markBattleLoss` based on result |
| `Scene_Gameover.prototype.start` | Calls `markGameOver()` |
| `Game_Action.prototype.executeDamage` | Calls `recordDamageDealt` or `recordDamageTaken` |
| `Game_Interpreter.prototype.pluginCommand` | Handles `GAMEMORY` plugin commands |

If the Debug Window is enabled, it also hooks into:
- `Scene_Map.prototype.update` (hotkey detection)
- `Scene_Battle.prototype.update` (hotkey detection)

### Save/Load Integration

Gamemory serializes into the standard MV save file automatically. The data is stored under `contents.gamemory` in the save object.

**Loading old saves:** If a save was made before certain fields were added (e.g., damage tracking), the plugin detects this and migrates gracefully -- missing fields get their default values (0 or empty object). No data is lost.

**The `_GAMEMORY_SKIP_NEXT_MARK` flag:** After loading a save, the first `Game_Map.setup()` call is skipped to prevent double-counting the current map.

### Extending Gamemory

To add new tracking capabilities from another plugin:

```js
// Add a new field to Game_Gamemory
var _old_init = Game_Gamemory.prototype.initialize;
Game_Gamemory.prototype.initialize = function() {
    _old_init.call(this);
    this._myCustomData = {};
};

// Add a public API function
Gamemory.getMyCustomData = function() {
    return $gameGamemory ? $gameGamemory._myCustomData : {};
};
```

> **Important:** `Game_Gamemory` is defined inside the plugin's IIFE closure and is **not** globally accessible. However, because the class is attached to instances that get saved/loaded, your extensions on `Game_Gamemory.prototype` will work as long as your plugin loads **after** Gamemory in the plugin list. The `window.Gamemory` API object and `window.$gameGamemory` instance are both global and freely accessible.

### Debug Window API

Other plugins can interact with the debug window:

```js
Gamemory.isDebugWindowEnabled()       // Boolean: is the debug window feature on?
Gamemory.getDebugHotkeyCode()         // Number: keycode of the hotkey
Gamemory.getDebugHotkeyLabel()        // String: display name of the hotkey (e.g. "C")
Gamemory.openDebugWindow()            // Programmatically open the debug window

Gamemory.getDebugCategories()         // Array of { symbol, name } for main categories
Gamemory.getDebugSubCategories()      // Array of { symbol, name } for subcategories
Gamemory.getDebugEntries(cat, subCat) // Array of entry objects for a given category
```

---

## Compatibility Notes

- **Plugin order:** Gamemory should be placed **above** any plugins that depend on it, and **below** core/base plugins.
- **Save compatibility:** Adding Gamemory to an existing save is safe -- a fresh `$gameGamemory` will be created. Removing it from a save that had it is also safe (the extra save data is simply ignored).
- **Battle systems:** Works with the default MV battle system. Third-party battle systems that still call `BattleManager.setup`, `BattleManager.endBattle`, and `Game_Enemy.die` will work. Systems that bypass these may not trigger automatic tracking -- use the manual `mark*` functions in that case.
- **No dependencies:** Gamemory has no external plugin dependencies.

---

## License

See the project's license file for usage terms.
