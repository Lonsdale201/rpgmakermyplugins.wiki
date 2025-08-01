# Interactive Map Elements Addon

**InteractiveMapElements** is an addon plugin for the main **Interactive Rpg Map** system used in **RPG Maker MV**.  
> **Load Order Warning:** Make sure this addon is loaded *after* the main plugin to ensure proper functionality.

---

## Purpose

This addon allows you to place custom elements—commonly referred to as **POIs (Points of Interest)**—on your world maps. These points can be represented as custom images (sprites), enabling interactive destinations on the game map.

These POIs enhance your world by allowing players to:

- **Teleport** to new locations on click  
- **Trigger common events**  
- **Load other map-based areas** dynamically  
- **Display a portrait window** showing the element’s name, description, and image

<img width="1024" height="850" alt="image" src="https://github.com/user-attachments/assets/83dfc667-925f-43ca-9634-baa902ec958f" />


---

## Image Folder Setup

> [!IMPORTANT]
> Before you begin using this plugin, **create the following folder** inside your project's `img` directory:

**All element images must be placed in this folder.**

---

## Use Case Example

Imagine a large world map with 5–10 locations a player can visit. With this addon:

- You place unique images for each location (POI)
- Configure interactivity per element
- Optionally show a **portrait popup** for extra detail

> To attach game events to these POIs, you’ll need a different addon dedicated to event-based integrations.

---

## Interaction Types

Each POI supports one of the following **interaction types**:

- **Teleport to Map Location**
- **Trigger a Common Event**
- **Load a different Map**

You can also define a **multi-action menu** (max 3 options) for a single POI, letting the player choose from several available actions.

---

## Global Plugin Parameters

| Parameter Name | Description |
|----------------|-------------|
| `Show Element Labels` | Toggle visibility of element names under their images on the map |
| `Portrait Text Window Height/Width` | Size of the window showing the name and description |
| `Portrait Image Window Height/Width` | Size of the image window (portrait part) |
| `Portrait Window Skin` | Custom skin for the portrait window |
| `Options Window Skin` | Custom skin for the action menu |
| `Options Menu Font Size` | Font size for the selectable options menu |

The **Portrait Window** consists of two main areas:
1. **Image panel** (portrait)
2. **Text panel** (name + description)

---

## Elements Configuration (Structured)

Similar to the map configuration in the main plugin, each POI (element) is defined inside the plugin parameters section under `ELEMENTS CONFIG`.

### Available Element Settings:

| Setting | Description |
|---------|-------------|
| `MAP ID` | Critical setting. This specifies on which map the element will appear. Use the actual map ID from your Map Editor (e.g., 004 = `4`) |
| `Element Name` | Name to be displayed under the sprite and in the portrait window |
| `Element Image` | Filename of the image from `img/interactivelements/` |
| `Position X` | X-coordinate in tiles (based on Map Editor grid) |
| `Position Y` | Y-coordinate in tiles (based on Map Editor grid) |
| `Initially Visible` | If `false`, the element is hidden until activated via plugin command |
| `Max Element Width` | Max width (in pixels) of the image shown |
| `Max Element Height` | Max height (in pixels) of the image shown |

---

## Notes

- This plugin is part of a modular system and expects you to be using **Interactive Rpg Map** as your core map interface.
- Designed for **RPG Maker MV**
- Best used in tandem with structured narrative maps and multiple world travel zones

---


## Portrait System

This is an optional bonus window that appears **within the map**, triggered by specific interaction types such as:

- `Open portrait window`
- `Open portrait and option window`

The **Portrait Window** includes the following elements:

### Portrait Image

Displayed at the top of the window as the main visual representation of the POI.

### POI Description

Appears below the portrait image. This section includes:

- The **name** of the element
- A short **description**

### Portrait Badge

An additional decorative image displayed in the **top-left corner of the portrait image** (can be used for flags, emblems, etc).

---

## Interactable

Use this parameter to determine whether the POI should be interactable **by default**.

- If set to `false`, the POI will **not respond** to clicks unless activated via a plugin command.
- This setting can be overridden during gameplay.

---

## Type of Interaction

Defines what action is performed when a player clicks on the POI. The following interaction types are available:

| Interaction Type | Description |
|------------------|-------------|
| `Open portrait window` | Opens only the portrait information window |
| `Open option menu` | Opens a menu with up to three custom-defined actions |
| `Open portrait and option window` | Combines both portrait info and interaction menu |
| `Teleport to map` | Instantly teleports the player to a specified map/position |
| `Open / load the related map` | Transitions the player to a related map (not teleport); the player can return with Backspace (or another key if configured) |
| `Run common event` | Executes a common event defined in your project |

---

## Related Map ID

Required when using the `Open / load the related map` interaction type.  
Specify the **target map ID** to load.

---

## Teleport Location

Used with the `Teleport to map` interaction.

Example value:

`MAP002 (2,1) Left`


- `MAP002` → The name of the target map (not the ID)
- `(2,1)` → Coordinates on the target map (X,Y)
- `Left` → Optional: the facing direction of the player after teleport (can be omitted)

---

## Run Common Event

Specify which **Common Event** from your project to run when the POI is triggered with the `Run common event` interaction.

---

## Battle Processing

You can start the battle immediately. You must enter the exact name of the **Troop,** and you can also enter the following as an additional parameters: **gameover canescape**

---

## Interaction Options (for Option Menu)

These define the **choices** that appear in the interactive menu when using the `Open option menu` or `Open portrait and option window` types.

Each option consists of: command:Label

- `command` → A predefined action
- `Label` → The text shown in the menu

### Supported Commands:

| Command | Description | Example |
|---------|-------------|---------|
| `openload` | Loads a related map | `openload:Explore` |
| `teleport` | Teleports the player | `teleport:Travel` |
| `runcommonevent` | Runs a common event | `runcommonevent:Activate` |
| `battle` | Start battle| `battle:Fight!` |

> Note: These menu options require the relevant parameters (like `Related Map ID`, `Teleport Location`, etc.) to be defined above.  
> This makes the interaction menu **partially hybrid**, as menu entries still rely on base-level parameters.

<img width="650" height="450" alt="image" src="https://github.com/user-attachments/assets/eb87a414-c5d7-439f-939f-8bfc26838808" />

> [!TIP]
> These menu options require the relevant parameters (like `Related Map ID`, `Teleport Location`, etc.) to be defined above.  
> This makes the interaction menu **partially hybrid**, as menu entries still rely on base-level parameters.
