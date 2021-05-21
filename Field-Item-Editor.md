## Game Structure

To understand how the game works, think of the map as a coordinate grid, with each cell (X,Y) being a single tile. Each tile can have a different model & collision/interact-ability rules.

The game stores the tiles in a Top->Down, Left->Right order, as opposed to storing them per-acre in a Left->Right, Top->Bottom order.

The game stores multiple things:
* Terrain Tiles
* Item Layer 1 (ground layer)
* Item Layer 2 (stacked item layer)
* Item Layer 1 Activation Flags (not editable in NHSE)
* Item Layer 2 Activation Flags (not editable in NHSE)

Coordinates/Acres:
* Ocean acres are not included in the terrain map. The ocean acres cannot be traversed, hence not having data.
* Beach acres are included in the terrain map. Do note that not all tiles can be changed in game, depending on the acre. 
   * Only the grassy tiles can be changed. Sand, rocks, river mouths, docks, and ocean-side beach tiles cannot be changed.
   * You may still place items with the Field Item Editor on the beach, but be wary of invisible walls for the wavefront.

## Summary

NHSE provides a combination terrain-field item editor, allowing you to modify the map terrain without the restrictions imposed by the game terraforming rules, and place/move items as you wish.

**It is recommended to back up your map and item layers prior to making any edits.**

* Terrain Tiles are laid out in a grid matching the game's map. 
* You can move the viewport to view a different area of the map by clicking on the Map image, or changing the viewed acre combobox / arrow buttons.
* The editor has two modes: 
   * Terrain mode (view/set/delete terrain tiles)
   * Item mode (view/set/delete item tiles)
* Right click a tile to see the available actions:
   * View: Loads the tile's data to the tile editor.
   * Set: Writes the tile editor data to the requested tile.
   * Delete: Resets the tile (terrain = flat base without elevation, item = none).
* Alternatively, the Ctrl, Shift, and Alt key + Mouse click to do the respective actions (above) without right clicking.

## Terrain Tiles

Tiles have the following properties:
* UnitModel type, which tells the game which terrain model to load for the tile when generating the map. 
* Elevation, which tells the game how high the tile is off of the ground level (0).
* Rotation: Land Making Angle will set rotations. 0 is the default, 1-3 will make the tile rotate counter-clockwise 90 degrees.
* Edging style: 
   * Edging styles are a little complicated. There are 20 styles. And if the wrong style was placed, the tile would look very unnatural. But if you just want to make a big square, use 8A, 3C, and 5B (see below details).
   * Center tiles use 8A (Such as RoadWood 8A), corner tiles use 3C, edge tile use 5B
   * Set the Land Making Angle from 0-3 to match the edging style. For example, for 5B edge tiles, the left edge is 0, the bottom edge is 1, the right edge is 2, and the top edge is 3. For 3C corner tiles, the left top corner is 0, the left bottom is 1, the right bottom is 2, the right top is 3.

## Terrain Brushes

Terrain brushes helps placing tiles with predefined UnitModel and rotation.
Go in Terrain tab, select Terrain mode, and click Terrain brushes.
Click on the tab of your choice, choose a tile/elevation and brush size, and don't forget to click the brush icon (otherwise you stay in classic click mode).
Randomize tile variation affects the (nort, south, west, east) borders who will have a random model between the 4 possibles.

When you paint more than one tile a time , uncheck "Move Field Item Editor on mouse drag" so you'll be able to move your brush freely, and check it again or click on the minimap to change the grid view.

## Terrain Tile Bulk Manipulation

The program allows you to do modifications to all tiles on the map. Bulk manipulations are provided for convenience, if you are wanting to overhaul your map.
* Zero out all elevation (does not remove cliffs).
* Set the current tile (in the Tile Editor at the top right) everywhere.

## Field Items

Similar to the [Terrain Editor](https://github.com/kwsch/NHSE/wiki/Terrain-Editor), NHSE provides a field item editor to indicate what items are dropped, and the ability to modify what is placed. Compared to a single Terrain tile, a Field Item tile is 1/4th the size (it is 2x2 to fit into a Terrain tile). This allows half-coordinates for placing items, although the game might not allow you to do so naturally.

## Items
Adjusting the value for `Flag0` changes whether an item will be displayed in-game as dropped, rotated, buried, or placed.

   * `0`: Placed.
   * `1`: Right turn (90 degrees).
   * `2`: Backwards turn (180 degrees).
   * `3`: Left turn (90 degrees).
   * `4`: Buried.
   * `20`: Dropped.



## Extension Tiles

Each placed item has a root tile, which then has "extension" tiles that point back to the root node. If an item is 3x3, it will have a root node in the top left corner, followed by 8 extension tiles to occupy the rest of the item's space. The program will indicate these extension items with crude directional lines (which point back to the root tile).

If the tile is an extension (indicated by Item ID = 0xFFFD), then it will be displayed as such. The data for the item is interpreted differently from the root node, as it needs to instead include the extension dimensions and the type of item the root node is, rather than the default item structure.

Normally, you don't have to worry about extension tiles as the program provides checkboxes to handle things automatically for you. If you want to manually manage extension tiles, turn off the associated checkboxes in the editor.

## Field Item Bulk Removal

NHSE provides multiple options to remove items from the map. By default, they are only removed from the currently viewed grid spaces. To have the removal apply to all tiles on the map, hold SHIFT when selecting the removal option.

* Remove Objects: Removes all non-held items, such as Stone, Tree, Weed, Fence, etc.
* Remove Held Items: Removes all held items that were manually placed by your player character; not things that are morphed into terrain objects like Trees, Flowers, or Fences.

## Buildings

Selecting `Field Items` gives the option to move, rotate, change the type, or remove buildings, bridges, inclines, and the plaza.

Remove buildings, bridges, or inclines:
* Click the building, bridge, or incline you'd like to remove from the menu shown and change the value for the `Building Type` to `0`.

## Export/Import

* Export/Import all tiles to share your map terrain and items (separately).
* Export/Import an acre to back up a single acre.
   * The program will automatically grab/place the correct tiles.
   * Ensure the correct acre is selected before exporting/importing. Double check the suggested file name!
* Export/Import your building list and be sure to take note of the Plaza coordinates.