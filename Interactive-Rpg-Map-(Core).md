# ⚡ Quick Setup Guide – Get Results Instantly

If you want to **see results immediately**, follow this quick setup process. This guide skips advanced features and focuses on showing a map image on your current map.

---

## Step 1: Use Default Plugin Settings

Do **not** change any plugin parameters yet.  
Leave everything as it is for now — the default setup will work.

---

## Step 2: Export Your Map as Image

Inside RPG Maker MV:

1. **Right-click** the map in the map list  
2. Choose **"Save as Image"**  
   This will export a `.png` image of your current map.

<img width="413" height="469" alt="image" src="https://github.com/user-attachments/assets/e9ef18dd-b1ab-4620-b86f-bce9a0922f1c" />


---

## Step 3: Place Image in the Correct Folder

1. Go to your project’s `img/` folder  
2. Create a new folder named `maps`  
3. Move your exported image into this folder  
4. Rename it if you want (this name will be selected later in the plugin setup)

---

## Step 4: Link Your Map in Plugin Settings

In the **Plugin Manager**:

1. Locate the `InteractiveRpgMap` plugin  
2. Find the parameter called: **`SETUP YOUR MAPS`**  
3. Double-click to open the configuration editor

Here you can define **one or more maps** and override global settings per map if needed.
<img width="486" height="537" alt="image" src="https://github.com/user-attachments/assets/b68c4fd9-8d89-4661-857f-3842b4ec297b" />

<img width="518" height="492" alt="image" src="https://github.com/user-attachments/assets/b7931f5e-017a-401f-b00d-c1e0f11731b0" />

---

## Step 5: Define Map Parameters

To make the map show up properly, only the **following fields are required**:

### ✅ `Target Map ID`
It is important to specify the ID of the editor map for which you want to set the map. When you open a map in the editor, you will find the id, e.g. 004. You only need to enter the 4; the 00 is never needed.

> Example: `"4"`

###  `Custom Map Name` *(optional)*
This is a **display name** shown on top of the map. You can leave it empty. This name appears in the top level window system. If you use it. Or, on the map itself.

### `Enable Player Tracking`
Turn this on or off depending on whether you want the player to appear on the map.

---

## Notes for Quick Testing

- Any value set to `0` usually means “use global/default” — leave them as-is for now.
- You can always come back later to add map switching, POIs, or NPC overlays.

---

## Don't Forget: Controls Plugin Required!

> **Important**:  
To actually open the map in-game, you **must also install and enable** the `InteractiveRpgMapControls` plugin!

This plugin handles the **hotkey** or **menu integration** for map opening.  
Without it, the map cannot be opened by the player — unless you call it manually via Plugin Command.

### How to Use

- After installing the plugin, go to its parameters.
- Set the key or method the player will use to open the map.
  - Example: open the map using the `M` key.

✅ That’s it! You now have a working map overlay for your selected map.




## How to Create a Map?

If you want to track the player's position as accurately as possible, you should export your finished map directly from RPG Maker MV.

**Steps:**

1. Right-click the map in the map list.
2. Select **"Save as Image"**.

This way, you'll know the exact resolution of the image you need to work with. The best approach is to redesign your map based on this exported image.

> [!NOTE]
> Create a **maps folder** inside the **img folder**, because this is where you will be able to load the map images for tracks.

---

### Global Pixels Per Tile

You can fine-tune position accuracy with the **Global Pixels Per Tile** setting.

- Common values: `24` or `48` (24 is generally the most accurate).
- You can override this setting **per map** if needed.
- A correct PPT ensures accurate coordinate alignment between the player and the image.

---

### Map Window Width & Height

These control the size of the visible map window.

- Defined in **percentage of the game window** (e.g., 75 = 75% of the screen).
- If set to `100%`, the map covers the entire game screen.
- Recommended range: **70–90%** for best visual balance.

---

### Image Scale Mode

This determines how the loaded map image behaves inside the window:

- `Cover`: Fills the entire window. **(Can cause blurring if the resolution is mismatched.)**
- `Contain`: Fits the entire image within the window (letterbox style).
- `NoUpscale`: Shows image in native resolution, without scaling up.

---

> ⚠️ **IMPORTANT TIP**

If your game is running in a different resolution than the exported image, the **Cover** mode might cause pixelation. It’s highly recommended to experiment with these settings early in development and lock in your desired game resolution.

Just like PPT, the **Image Scale Mode** can also be overridden on a per-map basis.

## Additional Related Features

---

### Text If No Map Found / Fallback Image

These settings allow you to handle cases where a map is **not defined** in the plugin’s map list.

- **Text if no map found** – Display this message if the player opens the map where no map is configured.
- **Fallback image** – Instead of text, you can show a custom image.
- **Enable global fallback** – If ON, fallback behavior activates for all undefined maps.

> 💡 **Tip:**  
> If both text and image are set, the **image takes priority** over the text.

---

### Open / Close Map Sounds

You can set **sound effects** that play when the map opens or closes.

- Files must be placed inside the `audio/se/` directory.
- Works just like other sound file parameters in RPG Maker MV.

---

### Player Marker Settings

You can enable a **player marker** that shows the player’s current position on the map.

- Use either a **custom image** or built-in shape-based marker.
- For built-in markers, you can configure:
  - **Shape**: Circle, Square, Triangle, Diamond
  - **Color**
  - **Size**
  - **Pulse animation** (on/off)

> 🔁 If you choose the **Triangle**, it will rotate based on the player’s facing direction!

You can also **override the tracking behavior per map**, in case you don’t want the marker on certain maps.

####  Player Tag Label

If you want, you can also display text next to the player's name. For example, you can write "You" to indicate that this is the player.

---

### Show Top Level Window

This setting controls the optional **top-level window** that appears **above the map**, spanning the same width as the map window.

- Enable it by setting to `true`.
- This window can **dynamically display various data elements** while the map is open.
- You can customize:
  - **Font size** (`Top level font size`)
  - **Layout alignment** (`Top level justify`)
  - Which **elements to show**

Recommended if you want to show **map names**, **selected POIs**, or **breadcrumb navigation**.

---

### Top Level Elements

Click the `Top Level Elements` parameter to edit the list of items to display.  
This is a **text array**, where each entry defines one dynamic element per line.

#### Supported Commands:

| Command         | Description                                                                                      |
|----------------|--------------------------------------------------------------------------------------------------|
| `showmapname`       | Displays the name of the current map. Must be defined in the map's plugin config (`Custom Map Name`). |
| `showdesc`      | Displays the description of the current map. Must be defined in the map's plugin config (`Ma Description`). |
| `showselected`  | Shows the name of the **currently selected** POI or NPC (works if using InteractiveMapElements or InteractiveMapNpc). |
| `showbreadcumb` | Shows a breadcrumb-style path of map hierarchy (e.g., `World / Caveroom`) if parent-child maps are linked. |
| `showbreadcumb topleveloff` | Shows a breadcrumb-style path of map hierarchy (e.g., `World / Caveroom`) if parent-child maps are linked but remove the first top parent  |
| `showcoord` | Technically, it is more useful for debugging. It shows the coordinates of the player's current position. No further settings are required. |
| `openmap:2` | Displays a button with the specified name. The button name is the name given to the map. The number after the colon(:) is the mapeditor ID. Clicking on it loads that map. |

You can include **multiple elements at once** to display them side-by-side in the top window.

Example:

`showmap`
`showselected`
`showbreadcumb`

---

### Map Window Design

Customize the appearance of the map window.

#### Window Design Mode

- `Default`: Uses the standard RPG Maker MV window style.
- `Custom Window Skin`: Lets you assign a **unique window skin** for the map screen only.
- `No Window`: Completely hides the window frame and background.

> ⚠️ If you use a custom window skin, place the image in `img/system/`  
> and **avoid naming it "Window"** to prevent replacing the default UI skin.

#### Map-only Window Skin

Set a **dedicated window skin** used only for map display.

#### Letterbox Underlay Image

- This applies when the **Image Scale Mode** is set to `Contain`.
- Since `Contain` mode may not fill the screen completely, you can display a **background image layer** (e.g. fog, pattern) to fill the gaps.
- This image **scales in “cover” mode**, ensuring full coverage.

---

### Frame Image

You can set a **custom decorative frame** on top of the map.

- Useful if you want a stylized, non-default UI border.
- Position and scaling can be fine-tuned with:
  - `Frame Padding`
  - `Offset X` and `Offset Y`

> ⚠️ **Warning:**  
> This feature is advanced and may require trial-and-error to get right.  
> It’s best used if your map design is consistent in size.

---

### GUI: Scroll Indicators

If your map is scrollable, **scroll indicators** will appear when needed:

- Shows arrows at the edges of the map to indicate you can scroll further.
- Can be **enabled/disabled globally**.
- Supports:
  - **Custom size**
  - **Color**
  - *(Future support planned for pulse animation and custom images)*

## Map Definitions & Loading

---

The final plugin setting group — **`MAPS`** — allows you to define **per-map configurations** using a structured format. Each map entry lets you customize how that map is rendered and behaves in the interactive map system.

---

### Structured Parameters

#### `Target Map ID`  
It is important to specify the ID of the editor map for which you want to set the map. When you open a map in the editor, you will find the id, e.g. 004. You only need to enter the 4; the 00 is never needed.

> Example: `"4"`

#### `Custom Map Name`  
Optional name that appears at the **top-center of the map screen**. This is shown as plain text unless the image version is used.

#### `Custom Map Name as Image`  
Display the map name as a **custom image** instead of text.  
- Place your label image inside the folder: `img/maplabels/`
- Leave this blank to skip map name display entirely.

#### `Choose the position`
Where to draw the map name (Custom map name or Custom map name as img) inside the map window. (not affect the **Top level window**)  

- Top left
- Top center
- Top right
- Bottom left
- Bottom center
- Bottom right


#### `Map Name Auto Scale`  
If the image is too large, this setting can **auto-scale** it down.  
Still, it's best to create the label image at a small size (e.g. 150×100px) to begin with.

---

### Fullscreen Map Image

#### `Fullscreen Map Image`  
This is the **main map image** for the selected map.

- Place all map images inside `img/maps/`
- If the folder doesn't exist, create it manually.

#### `Scale Mode (override)`  
This functions the same as the global **Image Scale Mode**, but allows you to override it per-map.  
- Leave empty to inherit the global setting.

#### `Pixels Per Tile (override)`  
Same logic as the global setting.  
- Leave empty to use the global value.
- Use a specific value only if this map requires a different tile-to-pixel ratio.

---

### Map Alignment Settings

#### `Image Offset X / Y`  
Lets you **shift** the start point of the image rendering.

- Offset X: Left margin before the first tile  
- Offset Y: Top margin before the first tile  
- `0` means image starts from the top-left pixel

> 💡 Keep these at `0` unless you’re working with non-standard map image sizes.

#### `Image Map Width / Height`  
Defines the size of the **usable area** of the map image.  
- `0` means the image extends until the edge (minus the offset).  
- Useful when your map image is **cropped or resized**.

> Recommended to keep both at `0` unless you're working with a modified map image.

---

### Enable Player Tracking

This setting overrides the global tracking toggle on a **per-map basis**.

- Useful when you want the player marker **disabled on specific maps**.

---

## Conditional Map Visibility

You can restrict access to each map based on in-game conditions.

### Available Conditions:

- The player owns a **specific item**
- A party member has learned a **specific skill**
- A **specific actor** is in the party
- A **specific switch** is ON

### Logic:
- These conditions use **OR** logic  
  → If **any one** is true, the map is accessible.

### Custom Fallback Messages:

Each condition has an optional fallback message:

- `If not have item`
- `If not learned the right skill`
- `If switch is off`
- `If actor is not in party`

Use **RPG Maker MV control characters** in the text:


`\C[10]You need the special item to read this map\C[0]`
`\I[64] \C[2]Only available after unlocking the shrine\C[0]`

### Optional Addons

**Maps can have additional elements and NPCs/events placed on them using other plugins:**

    `InteractiveMapElements:` Place custom elements (buildings, icons, etc.)

   `InteractiveMapNpc:` Display live event markers (NPCs) on the current map
    (Note: NPCs are only available for the current map at runtime due to technical limitations)

Interactivity such as teleporting, opening related maps, or triggering common events can also be configured through these addons.