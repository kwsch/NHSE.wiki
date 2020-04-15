## Game Structure

To understand how the game works, think of the map as a coordinate grid, with each cell (X,Y) being a single tile. Each tile can have a different model & collision/interact-ability rules.

The game stores the tiles in a Top->Down, Left->Right order, as opposed to storing them per-acre in a Left->Right, Top->Bottom order.

Coordinates/Acres:
* Ocean acres are not included in the terrain map. The ocean acres are not traversable, hence not having data.
* Beach acres are included in the terrain map. Do note that not all tiles can be changed in game, depending on the acre. 
   * Only the grassy tiles can be changed. Sand, rocks, river mouths, docks, and ocean-side beach tiles cannot be changed.
   * You may still place items with the Field Item Editor on the beach, but be wary of invisible walls for the wavefront.

## Summary

NHSE provides a terrain editor, allowing you to modify the map terrain without the restrictions imposed by the game terraforming rules.

**It is recommended to back up your map prior to making any edits.**

* Terrain Tiles are laid out in a grid matching the game's map. 
* You can move the viewport to view a different area of the map by clicking on the Map image, or changing the viewed acre combobox / arrow buttons.
* Right click a tile to see the available actions:
   * View: Loads the tile's data to the tile editor.
   * Set: Writes the tile editor data to the requested tile.
   * Delete: Resets the tile back to *Base* (flat terrain without elevation).
* Alternatively, the Ctrl, Shift, and Alt key + Mouse click to do the respective actions (above) without right clicking.

## Tiles

Tiles have the following properties:
* UnitModel type, which tells the game which terrain model to load for the tile when generating the map. 
* Elevation, which tells the game how high the tile is off of the ground level (0).
* Rotation ???
* Edging style ???

A tile's **Unknown** fields are currently undocumented. If you're able to decipher how the game uses these fields, please document them and share it to the community!

## Export/Import

* Export/Import all tiles to share your map terrain.
* Export/Import an acre to back up a single acre (16,16). 
   * The program will automatically grab/place the correct tiles.
   * Ensure the correct acre is selected before exporting/importing. Double check the suggested file name!

## Bulk Manipulation

The program allows you to do modifications to all tiles on the map. Bulk manipulations are provided for convenience, if you are wanting to overhaul your map.
* Zero out all elevation (does not remove cliffs).
* Set the current tile (in the Tile Editor at the top right) everywhere.

## Field Item Editor

Similar to the Terrain Editor, NHSE provides a field item editor to indicate what items are dropped, and the ability to modify what is placed. Compared to a single Terrain tile, a Field Item tile is 1/4th the size (it is 2x2 to fit into a Terrain tile). This allows half-coordinates for placing items, although the game might not allow you to do so naturally.

Each placed item has a root tile, which then has "extension" tiles that point back to the root node. If an item is 3x3, it will have a root node in the top left corner, followed by 8 extension tiles to occupy the rest of the item's space. The program will indicate these extension items with crude directional lines (which point back to the root tile).