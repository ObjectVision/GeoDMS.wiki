_[[User Guide GeoDMS GUI]]_ - TreeView

## introduction

[[images/GUI/treeview.png]]

The Treeview is the main navigation component of the application. It presents the hierarchical structure of a configuration in a view like the Windows Explorer. By default, the first level items are shown (the root item is not shown, it's name in presented in the title bar). Each item in the tree (called a [[Tree item]]) is presented with a [[name|Tree item name]] and an icon. The main function of the icons is to show the default viewer for each tree item.

The selected item in the Treeview is the active item in the application. This is an important concept, as many functions of the application work on the active tree item. By clicking the right mouse button a pop-up menu can be activated, with a set of menu options that work on this active tree item. The [[DetailPage]]s also present information on this active item.

## icons

The main purpose of the icons is to show which default viewer is used for an item. Double-clicking or pressing the Enter key on a selected tree item activates this viewer. The following icons are used to indicate this default viewer:

|icon|description|
|----|-----|
| [[images/GUI/TV_globe.bmp]] |A [[data item]] that can be viewed in a map. This implies the [[domain unit]] of the data item has a geographic relation (see [[how to model]] for [[How to configure a coordinate system]]). Dependent on the geographic domain, the data is visualized in a [[grid]], [[point]], [[arc]] or [[polygon]] layer|
|[[images/GUI/TV_table.bmp]] | data item that cannot be visualized on a map (it has no geographic relation) but can be viewed in a Table.
|[[images/GUI/TV_palette.bmp]] | A data item that contains a palette (a set of classes).
|[[images/GUI/TV_container.bmp]] | A tree item with no data items and subitems that also have no data items. The 
icon is used for containers grouping other containers or units. 
|[[images/GUI/TV_container_table.bmp]] | A tree item with no data item, but with data items as subitems. All subitems of 
this item with the same domain unit can be viewed in a Table.
|[[images/GUI/TV_unit_white.bmp]]|  A tree item with no data item and no subitems, e.g. a unit.


 