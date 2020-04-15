## General

Similar to the [Terrain Editor](https://github.com/kwsch/NHSE/wiki/Terrain-Editor), NHSE provides a field item editor to indicate what items are dropped, and the ability to modify what is placed. Compared to a single Terrain tile, a Field Item tile is 1/4th the size (it is 2x2 to fit into a Terrain tile). This allows half-coordinates for placing items, although the game might not allow you to do so naturally.

## Extension Tiles

Each placed item has a root tile, which then has "extension" tiles that point back to the root node. If an item is 3x3, it will have a root node in the top left corner, followed by 8 extension tiles to occupy the rest of the item's space. The program will indicate these extension items with crude directional lines (which point back to the root tile).

If the tile is an extension (indicated by Item ID = 0xFFFD), then it will be displayed as such. The data for the item is interpreted differently from the root node, as it needs to instead include the extension dimensions and the type of item the root node is, rather than the default item structure.