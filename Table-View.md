_[[User Guide GeoDMS GUI]]_ - table view

## Table View

All [[data items|data item]] can be visualized in table view. One table presents [[data items|data item]] or a set of data items of the same [[domain unit]]. The table is the default view for items that cannot be visualized in a [[Map View]], these items can be:
- Data items for which the domain unit cannot be georeferenced, in the [[TreeView]] indicated by the icon: [[images/GUI/tools/TV_table.bmp]] 
- Containers with data items as [[subitem]]s (first level subitems). The first data item of this container determines the domain unit of the Table, all data items that have this same common domain unit are added to the table. These items are indicated by the icon: [[images/GUI/tools/TV_container_table.bmp]]
 

[[images/GUI/tableview.png]]<br>
_example of a table for a selection of municipalities in a region_

This table presents 4 columns ([[attributes|attribute]] for the [[domain unit]]: cbs_gemeente (selection of 13 municipality). The name and [[cardinality]] of this domain is presented in the title of the view.

For tables with attributes a first column is always automatically added, called _id_. This column presents the [[index numbers]] of the domain (for [[parameters|parameter]], such a column is not added. In this table, after the index number a name of the municipality is presented, between brackets). This can be achieved by configuring a label string attribute as [[subitem]] of the domain unit. In tables where [[relations|relations]] to this domain are presented, these labels are also shown. 

## activate table view  

As with the map view, a new table can be activated for a tree item, or the tree item can be added to an already opened table (if this opened view is of the same domain unit as the requested data item). The following table shows the possible actions to visualize a tree item in a Table and the results of the actions.

|action|no active table for the requested domain|active table for the requested domain|active table for other domain|
|------|------------------|----------------|----------------|
|**Double click** on active [[Tree Item]] (if Table is default viewer, indicated by the [[images/GUI/tools/TV_table.bmp]] or [[images/GUI/tools/TV_container_table.bmp]] icon)|New Table window with the requested data item or all the subitems at the first level of the found domain.|Data item or subitems at the first level with the same domain unit are added to the active table. |New Table window with the requested data item or all the subitems at the first level of the found domain.|
|Main/pop-up menu option **Default View** (only if the Table is the default viewer, indicated by the [[images/GUI/tools/TV_table.bmp]] or [[images/GUI/tools/TV_container_table.bmp]] icon) on active [[Tree Item]]|New Table window with the requested data item or all the subitems at the first level of the found domain.|Data item or subitems at the first level with the same domain unit are added to the active table. |New Table window with the requested data item or all the subitems at the first level of the found domain.|
|Main/pop-up menu option **Table View** on active [[Tree Item]]|New Table window with the requested data item or all the subitems at the first level of the found domain.|Data item or subitems at the first level with the same domain unit are added to the active table. |New Table window with the requested data item or all the subitems at the first level of the found domain.|
|**Ctrl-D** on active [[Tree Item]]|New Table window with the requested data item or all the subitems at the first level of the found domain.|Data item or subitems at the first level with the same domain unit are added to the active table. |New Table window with the requested data item or all the subitems at the first level of the found domain.|
|**Drag and drop** active [[Tree Item]] to view area/active Table View|New Table window with the requested data item or all the subitems at the first level of the found domain.|Data item or subitems at the first level with the same domain unit are added to the active table. |New Table window with the requested data item or all the subitems at the first level of the found domain.|

## working with tables

The width of the columns can be adapted by moving the mouse to the header row (in light grey background color with the labels of the presented data item), on the border 
between two columns. Click with the left mouse button, keep this button pressed and 
move the mouse to the left or the right to change the size of the columns.
The sequence of columns can be adapted with drag and drop on the column header of 
a label. Click with left mouse button on a header, keep the mouse pressed and move 
the mouse to the requested position.
In the table, a cell or a column can get the focus. Click on a cell or a column header 
to set the focus. Also, a focus rectangle can be used to set the focus to multiple cells. 
Therefore, first set the focus to one cell and use the arrow keys to enlarge the focus 
rectangle (colored black). Also in a focus rectangle, there is always one focus cell 
(colored blue). 
User Guide GeoDMS GUI 7.309
45
If the Detail page Value Info is active, the whole path of how this selected data value 
in the Table is constructed is shown (see paragraph 5.6). The focus cell in the table is 
related to the information tool in the map view. If information is requested on a feature 
in the map view, the cell of the record of this feature receives the focus and vice versa. 
A column receives the focus by a left mouse click on the label of the column in the 
header row. With a right mouse click on the label a pop-up menu for the column is 
activated, with the options:
- Sort on data item name: To sort values ascending or descending
- Relative Display: to present the numeric values as percentage of the total
- Copy data item name: To copy the values of the item to a new data item with 
the name: data item name + Copy + SequenceNr, mainly relevant in 
classifications
- Remove data item name: to remove the selected column from the Table.
- Ramp Values: to ramp the values of a distribution, mainly relevant in 
classifications. This option is only available for not derived, numeric data items 
with more than one entry.
