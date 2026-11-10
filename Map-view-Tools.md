_[[User Guide GeoDMS GUI]]_ - [[map view|Map View]] tools

When a map view is active, the toolbar shows the tool buttons for the map view. 

This toolbar has the following tools:

## tools


|tool|description|
|----|-----|
| ![](images/GUI/tools/TB_save.bmp)| exports the active viewport to one bitmap or a set of bitmaps. It uses the export settings and the current roi.|
| ![](images/GUI/tools/TB_vcopy.bmp)| copies the full contents of the legend to the clipboard.|
| ![](images/GUI/tools/TB_copy.bmp)| copies the visible contents of the map view to the clipboard.|
| | |
| ![](images/GUI/tools/TB_zoom_all_layers.bmp)| makes the extent of **all layers** fit in the map view.|
| ![](images/GUI/tools/TB_zoom_active_layer.bmp)| makes the extent of the **active layer** fit in the map view.|
| ![](images/GUI/tools/TB_zoomin_button.bmp)| zooms in the map view: draw a rectangle.|
| ![](images/GUI/tools/TB_zoomout_button.bmp)| zooms out in the map view: click on a location.|
| | |
| ![](images/GUI/tools/TB_zoom_selected.bmp)| makes the extent of **the selected elements** fit in the map view.|
| ![](images/GUI/tools/TB_select_object.bmp)| selects elements in the active layer with a left mouse click (use Shift to add, Ctrl to deselect).|
| ![](images/GUI/tools/TB_select_rect.bmp)| selects elements in the active layer: draw a rectangle (use Shift to add, Ctrl to deselect). The tool also measures the diagonal and the area of the rectangle, and shows them in the lower right corner.|
| ![](images/GUI/tools/TB_select_circle.bmp)| selects elements in the active layer: draw a circle (use Shift to add, Ctrl to deselect). The tool also measures the radius and the area of the circle, and shows them in the lower right corner.|
| ![](images/GUI/tools/TB_select_poly.bmp)| selects elements in the active layer: draw a polygon (use Shift to add, Ctrl to deselect). The tool also measures the distance, the perimeter and the area of the polygon, and shows them in the lower right corner.|
| ![](images/GUI/tools/TB_select_district.bmp)| selects contiguous regions in the active layer: click on them (use Shift to add, Ctrl to deselect). The tool selects the region that you clicked, also in a grid whose range does not start at (0, 0). A click outside the grid selects nothing. An indirect grid layer shows the values of another domain unit through a relation per grid cell. On such a layer the tool is refused with _Cannot select a district on an Indirect Grid_, and the pop-up menu of the layer does not offer _Select District_.|
| ![](images/GUI/tools/TB_select_all.bmp)| selects all elements in the active layer.|
| ![](images/GUI/tools/TB_select_none.bmp)| deselects all elements in the active layer.|
| ![](images/GUI/tools/TB_show_selected_features.bmp)| shows only the selected elements.|
| | |
| ![](images/GUI/tools/TB_toggle_layout_3.bmp)![](images/GUI/tools/TB_toggle_layout_2.bmp)![](images/GUI/tools/TB_toggle_layout_1.bmp)| toggles between three layout options of the map view. By default, each map view shows the legend and the overview map. With the toggle layout tool, the user can select one of three options: <br>- legend and overview map visible (default) <br>- no legend and no overview map visible <br>- only legend visible, no overview map. <br>The tool shows a picture of the layout that you get when you activate it.| 
| ![](images/GUI/tools/TB_toggle_palette.bmp)| toggles between three options for showing or hiding palette information in the legend. By default, the legend shows palette information if the palette has 32 entries or fewer. With the toggle palette tool, the user can select one of three options:<br>- show palette information in the legend for each layer that has palette information<br>- show palette information in the legend for the active layer, if it has palette information<br>- show no palette information in the legend for any layer<br> Click the button to select the next option. The picture on this button does not change.|
| ![](images/GUI/tools/TB_toggle_needle.bmp)| shows or hides a horizontal and a vertical grid line, called a needle controller.|
| ![](images/GUI/tools/TB_toggle_scalebar.bmp)| shows or hides a scale bar in the bottom right corner of the map view.|



