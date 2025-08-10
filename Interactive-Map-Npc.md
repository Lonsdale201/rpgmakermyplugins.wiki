# InteractiveMapNpc Addon

**InteractiveMapNpc** is an addon plugin for the main **Interactive Rpg Map** system used in **RPG Maker MV**.  
> [!IMPORTANT]
> **Load Order Warning:** Make sure this addon is loaded *after* the main plugin to ensure proper functionality.

> [!WARNING]
> **For the interactions to work, please load the InteractiveMapManager plugin in the correct order! (Under the Map Elements plugin)**

---

## Usage

Show any event on the Interactive Map by adding an `IME` NOTE in the Event page:

<img width="1031" height="755" alt="image" src="https://github.com/user-attachments/assets/b11088d2-a7f2-4444-b1f3-80ba2e38b0b9" />


```
<IME>
```

### Options
- `<IME NONAME>` → hides the label under the icon (the label = the event’s name by default)  
- `<IME H:96 W:96>` → overrides the icon’s size (in pixels) on the map overlay  
- `<IME NOINT>` → the event remains visible but is **not** clickable on the map (no portrait window; also no `poi-click` emission). 

### Notes
- The event’s current character graphic is used as the icon. It live-syncs while the event moves.  
- Visibility also tracks the event (e.g. page changes / erased) on the player’s current map only.  
- You can place *any* event on the map, not just character NPCs.  

---

## Portrait Metadata (on the active page, in Comment commands)

Add comment lines to the event’s *active* page:

```
IMENAME: Evelyn
IMEDESC: Multi-line\ndescription supported.
IMEFACEIMG: Actor1_3
IMEBADGE: resident
```

### Meaning
- **IMENAME** → display name (overrides the event name for the label)  
- **IMEDESC** → description text (supports `\n` or `<br>` line breaks)  
- **IMEFACEIMG** → portrait image filename (loaded from the `faceImageDir` plugin param, default: `img/imecustomfaces`). Use filename without path; extension optional.  
- **IMEBADGE** → small text badge shown in the top-left of the portrait image window  

---

## Behavior
- If you provide IMENAME only, there is **no** portrait window on click (the label still shows IMENAME).  
- A portrait window opens on click only if both a name and a description exist.  
- The badge is drawn like a pill in the portrait’s top-left (no icon).  

---

## Extra IME Tag Option
- `<IME NOINT>` → the event remains visible but is **not** clickable on the map (no portrait window; also no `poi-click` emission).  

---

## Integration & Scope
- On NPC click, the plugin emits:  
  ```js
  IRMap.emit("poi-click", { poi })
  ```
  — useful for other plugins (e.g. router).  
- Only events on the player’s **current** map are drawn (by design, for live sync).  

---

## Tips
- The label under the icon can be globally shown/hidden via plugin parameters.  
- You can override icon size per-event via `<IME H:.. W:..>`.  
- Portrait window skin, image/text window sizes, and font sizes are configurable via plugin params.

