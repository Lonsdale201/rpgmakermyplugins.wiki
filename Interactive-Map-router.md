#Interactive Map router

**InteractiveMapRouter** is an addon plugin for the main **Interactive Rpg Map** system used in **RPG Maker MV**.  

> [!IMPORTANT]
> **Load Order Warning:** Make sure this addon is loaded *after* the main plugin to ensure proper functionality.

## InteractiveMapRouter

InteractiveMapRouter is an RPG Maker MV plugin that draws a live route to a POI (Point of Interest) when the player clicks it on the interactive world map.

### What it is useful for
- Gives players a clear visual path to selected locations.
- Makes large maps easier to navigate.
- Supports route visibility toggle and custom goal marker styles.

### How it works
1. The plugin listens for `poi-click` events from the interactive map system.
2. It resolves the clicked POI position (tile or image coordinates).
3. It finds the nearest valid route tiles (configured `RouteRegionId`) around:
   - the player
   - the target POI  
   within the configured snap radius.
4. It builds paths using 4-direction BFS:
   - Main path: only on `RouteRegionId` tiles
   - Connector path: from player to route network, avoiding excluded regions
5. It renders the final route as dashed line segments and optionally draws a goal `X`.
6. The route updates with camera movement, clears on map switch/scene close, and can be toggled on/off (default key: `R`).

### Rules
- No diagonal movement (4-direction only).
- Works only on the currently displayed player map.
- Excluded region IDs are never used for drawing.
- If no valid route is found, no path is drawn.
