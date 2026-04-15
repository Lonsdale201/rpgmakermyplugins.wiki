**InteractiveMapUserMarkers** is an addon plugin for the main **Interactive Rpg Map** system used in **RPG Maker MV**.  

> [!IMPORTANT]
> **Load Order Warning:** Make sure this addon is loaded *after* the main plugin to ensure proper functionality.

## InteractiveMapUserMarkers

InteractiveMapUserMarkers adds player-created map markers to the Interactive RPG Map in RPG Maker MV.

It allows players to place markers at precise map positions, attach/edit optional labels, select and delete markers, and keep all marker data persistent across save/load and map switches.

### What it is useful for
- Let players mark custom locations (quests, resources, notes, danger zones).
- Support personal navigation on large maps.
- Optionally gate marker placement with a consumable item.

### Core behavior
- `Shift + Click` (or mapped `modifier`) on empty map space creates a marker.
- `Shift + Click` near an existing marker selects it, blinks it, and opens label editing.
- `Enter` saves label text.
- Empty label is valid: marker remains without visible text.
- `Esc` cancels editing.
- `markerDelete` key action deletes the selected marker (when markers are enabled).
- Clicking POIs or changing map state safely closes active marker input to avoid UI conflicts.

### Marker rendering
- Marker types: `Triangle`, `Diamond`, `Circle`, `Dot`, or `Custom` image.
- Custom image is loaded from `img/system`, scaled so the longer side matches `MarkerSize`.
- Markers are drawn on their own sub-layer under the map marker layer and follow camera movement.
- Labels are separate text sprites and can be toggled by tapping the marker.

### Notes and feature toggles
- Markers can be globally enabled/disabled.
- Notes (label writing/editing) can be enabled/disabled independently.
- If notes are disabled:
- Marker placement still works.
- Label input does not open.
- Both toggles are persisted in save data.

### Consumable mode
- Optional consumable requirement per new marker placement.
- If enabled and required item is missing:
- Placement is blocked.
- Optional fallback message is shown (map closes first).
- Item is consumed only after successful marker creation commit.

### Persistence
- Marker data is saved per map ID in save contents.
- Runtime sprite references are stripped before save and rebuilt on load.
- Rebuild runs on `bitmap-loaded` and `map-switched` events.

### Plugin commands (MV)
- `EnableMarker` → enable marker create/edit/delete
- `DisableMarker` → disable marker create/edit/delete
- `EnableMarkerNote` → enable marker label editing
- `DisableMarkerNote` → disable marker label editing
- `DeleteAllMarker` → remove all markers from all maps

### Dependencies
- Requires InteractiveRpgMap core (`>= 1.4.1`).

### Parameters
- `MarkerType`
- `CustomMarkerImage`
- `MarkerSize`
- `MarkerColor`
- `Initial enable`
- `Disable Note`
- `Marker Consumable`
- `Required Item`
- `Fallback Message`
