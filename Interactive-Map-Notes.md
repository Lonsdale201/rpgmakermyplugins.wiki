# Interactive Map Notes

**InteractiveMapNotes** is an addon plugin for the main **Interactive Rpg Map** system used in **RPG Maker MV**.  

> [!IMPORTANT]
> **Load Order Warning:** Make sure this addon is loaded *after* the main plugin to ensure proper functionality.

## InteractiveMapNotes

InteractiveMapNotes adds a dedicated **Map Notes** scene with a map list and tabbed details view (`Info`, `Elements`, `Monsters`), including visibility rules, multiple layouts, and centralized pagination.

### What it is useful for
- Show lore/info pages per map in a structured UI.
- Display discovered map elements (POIs) and map-related enemies in one place.
- Control visibility based on progression (visited maps, defeated enemies).

### How it works
1. The plugin adds a **Map Notes** entry to the main menu (when enabled).
2. It builds the left map list from visible maps, then applies extra filters:
- IRMap visibility (`getVisibleMapIds` / `isMapHidden`)
- `<IMEMAP HIDDEN>` tag in map note
- optional `hideUntilVisited` check via `Gamemory.hasVisited(mapId)`
3. After selecting a map:
- Header shows optional map note image, map name, and short info.
- Bottom content switches between tabs:
- `Info`: wrapped description text
- `Elements`: POI list from `IME.getVisiblePoiSummaries(mapId)`
- `Monsters`: enemies extracted from map encounters (`MapXXX.json -> encounterList -> troops -> enemies`)
4. Tabs support **Grid/List** layouts with configurable columns/thumb sizes.
5. All content modes use a centralized paginator (`PgUp/PgDn`).

### Visibility and filtering
- Maps can be hidden by note tag: `<IMEMAP HIDDEN>`.
- Enemies can be hidden by note tag: `<IMEMONSTER HIDDEN>`.
- Optional defeated-only mode for monsters (`hideUntilDefeated`) uses `Gamemory.getEnemyKillCount(enemyId) > 0`.

### Commands
- `EnableMapNotes`
- `DisableMapNotes`

### Notes
- Menu availability is stored in `$gameSystem._mapNotesEnabled` (initialized from plugin parameter).
- Optional hotkey action is `mapNotesOpen` (typically bound by `InteractiveRpgMapControls`).
- Monster encounter cache is refreshed after battle end for the current map.

### Dependencies
- Uses `InteractiveRpgMap` APIs for map metadata and visibility.
- Uses `InteractiveMapElements` (`IME`) for Elements tab data.
- Uses `Gamemory` optionally for visited/defeated visibility checks.
