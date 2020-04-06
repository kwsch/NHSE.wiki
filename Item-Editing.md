## Behavior

* Items always have a default quantity of 1. Items that can stack use the "count" value to track how many *extra* the item has. If the count of an item is 7, then you have a total of 8.
* Flags are used to determine the color/variation of the item.
* Durability is stored in uses, counting upwards. Whenever the uses hits the threshold for that item, it breaks.

## Summary

NHSE provides an item editor to edit the Pocket, Storage, and other values. Items are color coded by ItemKind. 

To edit an item, right click on it to:
* View: Loads the item data to the editor on the right.
* Set: Applies the editor's values to the item in that slot.
* Delete: Resets an item to "nothing", an empty slot.

Hotkeys are provided for left clicking on items:
* Control-Click: View the item (as above)
* Shift-Click: Set the item (as above)
* Alt-Click: Delete the item (as above).
* Control-Alt-Click: Clone the item to all visible item slots.