# InteractiveRpgMap – Plugin Commands

This section lists all available plugin commands for the **InteractiveRpgMap** (core) plugin.

---

## Disable / Enable

### `DisableMap [current] [fallback...]`
Disables opening the interactive map. The OpenMap plugin command can override this command. Use **Force mode** for complete closure.
Options:  
- `current` → Only affects the **current** map.  
- `fallback` → *Optional*, can be either **text** or an **image filename** (`.png/.jpg/.jpeg/.bmp`).  
  - For images: loaded from the `img/maps/` folder (only the filename is needed, without path).  
  - For text: shown as a message to the player.  

**Examples:**
```
DisableMap
DisableMap current
DisableMap current No map available here yet!
DisableMap current worldmap_locked.png
```

---

### `ForceDisableMap [current] [fallback...]`
This is a complete lockdown, only the EnableMap command can reactivate it, and until it runs, the map cannot be opened. 8or as you have set it)

**Examples:**
```
ForceDisableMap
ForceDisableMap current
ForceDisableMap current No map available here yet!
ForceDisableMap current worldmap_locked.png
```

---

### `EnableMap [current]`
Re-enables map opening.  
- `current` → Only re-enables it for the **current** map.  
- If no argument is given, enables map opening **globally**.  

**Examples:**
```
EnableMap
EnableMap current
```

---

## Open

### `OpenMap [mapId]`
Opens the interactive map.  
If no `mapId` is given, it will open the map configuration associated with the **current** map.  

**Examples:**
```
OpenMap
OpenMap 12
```

## Close

### `CloseMap`
There are no extra parameters; when executed, it closes the currently open map.

**Example:**
```
CloseMap
```
---

## Notes
- Opening conditions (e.g. required item/skill/switch, minimum level, `requireVisitedOnce`) are defined in the plugin settings and per-map configuration.  
- If conditions are not met, the configured error message will be displayed.  
- `DisableMap` with a fallback option **overrides** the currently active fallback (both text and image

---

#  InteractiveMapElements – Plugin Commands

This document lists all available plugin commands for the **InteractiveMapElements** plugin.

>  **Important:** `<Elements name>` must match the name you defined in the configuration menu.  
> **Do not** include the `< >` symbols in the actual commands.

---

## Visibility Control

### `ShowElements <Elements name>`
Displays the specified element on the map.

**Example:**
```
ShowElements ForestHouse
```

---

### `DisableElements <Elements name>`
Hides the specified element from the map.

**Example:**
```
DisableElements ForestHouse
```

---

## Change Position

### `ChangeElementsPosition <Elements name> <X> <Y>`
Changes the position of the given element on the map. Coordinates are tile-based.

**Example:**
```
ChangeElementsPosition ForestHouse 10 6
```

---

## Change Image

### `ChangeElementsImg <Elements name> <New Image File>`
Changes the image of the specified element.  
You may include the file extension (e.g. `.png`), but it's optional.

**Example:**
```
ChangeElementsImg ForestHouse destroyedhouse
```

---

## Interactivity Toggle

### `ElementsEnableInteract <Elements name>`
Enables interactivity for the given element (e.g. makes it clickable).

**Example:**
```
ElementsEnableInteract ForestHouse
```

---

### `ElementsDisableInteract <Elements name>`
Disables interactivity for the specified element.

**Example:**
```
ElementsDisableInteract ForestHouse
```

---

### `ChangeElementsInteract <Elements name> <Interact type>`
Change the interaction mode of the given element (poi) to another one.
Parameters it accepts: portrait, options, both, teleport, openload, processbattle, runcommonevent

**Example:**
```
ChangeElementsInteract ForestHouse teleport
```
---

#  InteractiveMapNpc – Plugin Commands

### `removeeventfromthemap <eventID>`
Removes the event from the map. If you do not specify an event ID, it will attempt to remove the event for which the command was executed. Commands monitor the current event page.

**Example:**
```
RemoveEventFromThemap 3
```

---

### `addeventtothemap <eventID>`
Adds the event to the map. If you do not specify an event ID, it will attempt to add the event for which the command was executed. Commands monitor the current event page.

**Example:**
```
AddEventToThemap 3
```

# Interactive Map User Markers – Plugin Commands

This section lists all available plugin commands for the **InteractiveMapUserMarkers** plugin.

---

### `EnableMarker`
Allows the player to place markers.

**Example:**
```
EnableMarker 
```

---

### `DisableMarker`
Does not allow the player to place markers.

**Example:**
```
DisableMarker
```

---

### `EnableMarkerNote`
Allows us to add a comment to the marker

**Example:**
```
EnableMarkerNote
```

---

### `DisableMarkerNote`
Does not allow comments to be added to the marker

**Example:**
```
DisableMarkerNote
```
---

### `DeleteAllMarker`
Deletes all markers that have been placed. (all map)

**Example:**
```
DeleteAllMarker
```