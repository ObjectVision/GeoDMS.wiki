_[[User Guide GeoDMS GUI]]_ - table view

## Table View

All [[data items|data item]] can be visualized in table view. One table presents [[data items|data item]] or a set of data items of the same [[domain unit]]. The table is the default view for items that cannot be visualized in a [[Map View]], these items can be:
- Data items for which the domain unit cannot be georeferenced, in the [[TreeView]] indicated by the icon: [[images/GUI/tools/TV_table.bmp]] 
- Containers with data items as [[subitem]]s (first level subitems). The first data item of this container determines the domain unit of the Table, all data items that have this same common domain unit are added to the table. These items are indicated by the icon: [[images/GUI/tools/TV_container_table.bmp]]
 

[[images/GUI/tools/tableview.bmp]]
_example of a table for a selection of municipalities in a region_

## activate table view  

As with the map view, a new table can be activated for a tree item, or the tree item can be added to an already opened table (if this opened view is of the same domain unit as the requested data item). The following table shows the possible actions to visualize a tree item in a Table and the results of the actions.

|action|no active table for the requested domain|active table for the requested domain|active table for other domain|
|------|------------------|----------------|----------------|
|**Double click** on active [[Tree Item]] (if Table is default viewer, indicated by the [[images/GUI/tools/TV_table.bmp]] or [[images/GUI/tools/TV_container_table.bmp]] icon)|New Table window with the requested data item or all the subitems at the first level of the found domain.|Data item or subitems at the first level with the same domain unit are added to the active table. |New Table window with the requested data item or all the subitems at the first level of the found domain.|
|Main/pop-up menu option **Default View** (only if the Table is the default viewer, indicated by the [[images/GUI/tools/TV_table.bmp]] or [[images/GUI/tools/TV_container_table.bmp]] icon) on active [[Tree Item]]|New Table window with the requested data item or all the subitems at the first level of the found domain.|Data item or subitems at the first level with the same domain unit are added to the active table. |New Table window with the requested data item or all the subitems at the first level of the found domain.|
|Main/pop-up menu option **Table View** on active [[Tree Item]]|New Table window with the requested data item or all the subitems at the first level of the found domain.|Data item or subitems at the first level with the same domain unit are added to the active table. |New Table window with the requested data item or all the subitems at the first level of the found domain.|
|**Ctrl-D** on active [[Tree Item]]|New Table window with the requested data item or all the subitems at the first level of the found domain.|Data item or subitems at the first level with the same domain unit are added to the active table. |New Table window with the requested data item or all the subitems at the first level of the found domain.|
|**Drag and drop** active [[Tree Item]] to view area/active Table View|New Table window with the requested data item or all the subitems at the first level of the found domain.|Data item or subitems at the first level with the same domain unit are added to the active table. |New Table window with the requested data item or all the subitems at the first level of the found domain.|
