# InteractiveMapNpc Addon

**InteractiveMapNpc** is an addon plugin for the main **Interactive Rpg Map** system used in **RPG Maker MV**.

> [!IMPORTANT] 
> **Load Order Warning:** This is a required control plugin and must be placed **below** the other map-related plugins in the load order.

> [!WARNING] 
> **Controls and interactions will only work if the InteractiveMapManager plugin is also loaded in the correct order (under the Map Elements plugin)**

---

## Purpose
This control plugin defines the keyboard and mouse bindings used by the Interactive Map system and its addons. Without it, map navigation, marker placement, and related actions will not function.

---

## Default Controls
- **Open Map Key** (`m`): Opens or closes the interactive map.
- **Zoom In** (`numpad+`): Increases map zoom level.
- **Zoom Out** (`numpad-`): Decreases map zoom level.
- **Pan Left / Right / Up / Down** (arrow keys): Moves the map view.
- **Back Key** (`backspace`): Returns to the previous map state or closes certain overlays.
- **Marker Modifier Key** (`shift`): Hold this key and left-click on the map to place a marker.
- **Route Toggle Key** (`r`): Shows or hides the route display.
- **Delete Marker Key** (`delete`): Deletes the currently selected marker.

---

## Additional Behavior
- Disables map key responses when an input window is active (e.g., typing in a marker name).
- Ensures that modifier keys and custom bindings are properly mapped even if other plugins modify `Input.keyMapper`.
- Emits internal map actions such as `routeToggle` and `markerDelete` for other plugins to hook into.

---

## Integration Notes
This plugin should always be loaded **after** InteractiveRpgMap and any of its addons. The controls defined here are used by:
- InteractiveMapNpc
- Marker management plugins
- Route display features
- Any other system that interacts with the map scene

Without this control layer, those plugins will not receive the necessary input events.

Other supported bind:

backspace, tab, enter, space, shift, ctrl, alt, del, delete