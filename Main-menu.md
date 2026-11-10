_[[User Guide GeoDMS GUI]]_ - main menu

## Introduction

The main menu is used for generic functions like opening a configuration or tiling the viewer windows or to activate viewers for active [[tree item]]s.
In this page all the menu options are briefly described.

## File 

![](images/GUI/main_menu_file.png)

* **Open Configuration (Ctrl-O)**: Open a file dialog to select a new configuration. The current configuration is closed.
* **Reopen current Configuration (Alt-R)**: Reopen the current configuration with the same items expanded.
* _Reopen last Configuration (Alt-R)_: with no configuration loaded, the state in which the GeoDMS GUI starts by default, the same menu option and shortcut open the configuration that was open last, the first entry of the _Recent configurations_ list below. The option is disabled when that list is empty. See [[Desktop components]], section starting the application.
* **Quit**: Exit the application.<br>
![](images/GUI/horizontal_line.png)
* **_Recent configurations_**: The recently opened configurations are presented as separate menu items. Select a configuration with the mouse or by pressing the number on the keyboard. The number of configurations in this list is not limited. With the right mouse click a pop-up menu can be activated with the following two options:
  - _pin_ (in the future it will become possible to pin a configuration, not yet implemented)
  - _remove_: removes the configuration from the _Recent configurations_ menu options.      

## Edit

![](images/GUI/main_menu_edit.png)

* **Open in Editor**: Open the current item in the [[Configuration File Editor]] as configured in the Settings > Local machine options dialog, section Configuration File Editor. This option is also available from the pop-up menu of the [[TreeView]].


## View

![](images/GUI/main_menu_view.png)

The icons in this menu, in the Window menu below and on the title bar of every view window come from the same font as the [[TreeView]] icons, so a view and the item it shows are recognisable as the same thing. What they say differs: a tree icon says what an item *is*, a menu icon says which view the entry opens. Each entry is named after the view it opens, such as _Default View_, _Table View_, _Map View_ or _Bar Chart_.

The [[TreeView]] offers these same entries in its pop-up menu, where they act on the tree item you right-click.

* _Default View_: Activate the default viewer for the active [[data item]] (the option is only enabled for data items). The default viewer for all data that can be visualized in a map is the map view. For all other data items, the default viewer is the Table view. The entry carries the icon of the viewer it is going to open on the active item, so it shows the same icon as the _Map View_ or the _Table View_ entry below it. For data items and containers the icon in the [[TreeView]] also tells which of the two it will be. That icon says what an item *is* rather than which viewer opens on it, so the icon of a unit does not indicate a viewer.
* **Table View**: Activate the [[Table View]] for the active data item. The option becomes enabled if the tree item can be visualized in a table.
* **Map View**: Activate the [[Map View]] for the active data item. The option becomes enabled if the tree item can be visualized in a map.
* **Statistics**: Activate a Window with general statistics for the active data item. The option becomes enabled for data items. _The results in the Statistics view can differ slightly from calculated aggregated values. The Statistics view calculates all present values in a float64 format. If an aggregation is performed on a float32 data item, the results are rounded off after the calculations to a float32 format._

Each of the chart entries carries an icon of its own, and so does the window it opens. What tells the two bar icons apart is what tells the two charts apart: the bins of a histogram touch, the bars of a bar chart stand apart.

* **Histogram Chart**: Activate a chart with a histogram of the active data item's (classified) values.
* **Scatter Chart**: Activate a chart that plots the active data item's values against their row number, or against the X axis that their domain names (see below).
* **Line Chart**: Activate a chart that connects the active data item's values, in row order, with a line.
* **Bar Chart**: Activate a chart that draws the active data item's values as vertical bars.
* _Pie Chart_: Activate a chart that draws every row of the active data item as a slice of its total. The total is the sum of the values; each slice is sized by its share, drawn clockwise from twelve o'clock in row order, with its percentage inside when there is room. The legend on the right lists every row with its colour, its name (the _label_ attribute configured as [[subitem]] of the [[domain unit]], see [[Domain unit example]], or the row number when there is none), its value and its percentage. Right-click the layer in the legend and choose _Show chart as ... Donut_ to draw the slices as a ring with the total in its hole; the window title follows the choice. A null value is not a part, and a negative value cannot be part of a total: neither is drawn or counted, and the event log says how many values were left out. A boolean attribute counts every _true_ as one. Selecting slices works as in the other charts, with the selection tools of the toolbar, and a selection made in a [[Table View]] or [[Map View]] of the same domain colours the slices here. The chart is enabled for the same items as the other four charts: a data item with numeric or boolean values.

The title of a chart window names the kind of chart it shows: _Histogram of x_, _Scatterplot of x_, _Line Chart of x_, _Bar Chart of x_, _Pie Chart of x_ or _Donut Chart of x_. The title follows the chart, not the menu entry that opened it, so switching the drawing with _Show chart as ..._ in the pop-up menu of the layer control retitles the window as well.

* **Calculation times**: Activate a Window with the calculation times and memory usage of the last task that took more than 1 second to complete. This option becomes enabled if such tasks are available.
* **List of loaded Configuration Files**: Activate a Window with the currently loaded configuration files, including their read date & time.<br>
![](images/GUI/horizontal_line.png)
* **Toggle _component_**: Toggles the component on or off. 

### labels along the horizontal axis of a chart

The horizontal axis of a Scatter, Line or Bar Chart is labelled with the names of the rows: the _label_ attribute configured as [[subitem]] of the [[domain unit]], see [[Domain unit example]], the same attribute that the [[Table View]] shows after the index number and that the Pie Chart lists in its legend. An attribute named _LabelText_ is read as well. Nothing has to be configured beyond that subitem. The axis of a domain without one shows the [[index numbers]] of the rows, and so does the axis of a domain of more than 4096 rows, which cannot show a label per row anyway. A _label_ that fails to calculate costs the names, not the plot.

Each name is centred under the bar, the point or the category it belongs to. The outermost name is kept inside the band rather than cut off at the edge, so the first and the last one can sit slightly off centre.

Every row keeps its tick mark, but a name that would overprint the one before it is left out, so a chart over many rows shows only part of the names. Which names fit follows from the width of the window: widening it, or zooming in on part of the axis, brings more of them back.

The names appear on the default axis, the one that plots the values against the row number. Choosing an attribute in _Use as X axis ..._ in the pop-up menu of the layer control replaces them: a numeric attribute gives a numeric axis, and a non-numeric one, a string or a [[relation]], puts its distinct values side by side in order of first appearance and labels those positions with the values themselves. The vertical axis is numeric in every chart, as is the horizontal axis of a Histogram Chart, which plots class boundaries rather than rows. A numeric axis writes its tick values with the thousand separator when _Show thousand separator_ is activated in Settings > [[GUI options|GUI Options dialog]].

### the X axis that a domain names

A [[domain unit]] can name the X axis of its charts: the attribute of the domain with [[DialogType]] _XAxis_. A Scatter, Line or Bar Chart of another attribute of that domain then opens with that attribute on the horizontal axis, as if it had been chosen in _Use as X axis ..._, which shows it checked; _Row number (default)_ there goes back to the row numbers. For example, with

```
unit<uint32> Option: nrofrows = 3
{
   attribute<float32> Price      : [2.5, 4.0, 7.5];
   attribute<float32> TravelTime : [55, 40, 30], DialogType = "XAxis";
   attribute<string>  Label      : ['bus', 'train', 'car'];
}
```

the Scatter Chart of _Option/Price_ plots price against travel time. A domain unit that refers to another one, `unit<uint32> D := Option`, takes the X axis of _Option_, as it takes its _label_. The chart of the XAxis attribute itself, and a chart over a domain without one, plot against the row number. The X axis is taken when the chart opens, or when an attribute is dropped onto a chart window; _Use as X axis ..._ changes it afterwards.

## Tools

![](images/GUI/main_menu_tools.png)

* **Code analysis**: Four options to find out if the item configured is used in calculating results (This option is also available from the pop-up menu of the [[TreeView]]):
  - _set source_: set the item as source item to be analysed
  - _set target_: set the item as target item for the calculation process 
  - _add target_: add the item as target item for the calculation process
  - _clear target_: clear the item as target item for the calculation process
* **Eventlog filter**: Activate the filter to select the [[Eventlog]] messages.
* **Open the root configuration file**: Opens the root item in the [[Configuration File Editor]] as configured in the Settings > Local machine options dialog, section Configuration File Editor. This option is available here, as the root item can not be activated in the [[TreeView]].
* **Expand all items in the treeview**: This option expands a full configuration in the TreeView (can be time consuming). The option is mainly relevant for debugging purposes.
 
## Settings

![](images/GUI/main_menu_settings.png)

* **GUI Options**: Activate a dialog to [[set options for the GUI|GUI Options dialog]].
* **Local machine Options**: Activate a dialog to [[set options for the Local machine|Local machine Options dialog]].
* **Config Options**: Activate a dialog to [[override placeholder folders|Config Options dialog]] on the Local machine, in case such options are configured.

## Window

![](images/GUI/main_menu_windows.png)

* **Tile Windows**: Tile the currently opened data viewers. The tab presentation is changed to the standard Windows visualization. The area for the primary data views is fully used by the viewers.     
* **Cascade**: Cascade the currently opened data viewers. The tab presentation is changed to the standard Windows visualization.
* **Close**: Close the active view.
* **Close All**: Close all currently opened data views.
* **Close All But This**: Close all opened data viewers except the currently active data view
![](images/GUI/horizontal_line.png)
* **_Views_**: All opened data views are presented as separate menu items, each with the icon of the kind of view it is. The active view is marked with a check mark. Each view can be selected from this list.

## Help

![](images/GUI/main_menu_help.png)

* **About GeoDms**: Open the About GeoDms box for information on the GeoDMS version and the used components.
* **About Qt**: Opens the About Qt box for information on the Qt version used to develop the GUI
* **Wiki** : Opens the Wiki page of the GeoDms with documentation on how to use the GeoDMS
