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

