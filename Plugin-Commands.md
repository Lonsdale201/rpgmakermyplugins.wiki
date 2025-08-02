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
