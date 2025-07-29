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


