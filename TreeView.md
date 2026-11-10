_[[User Guide GeoDMS GUI]]_ - TreeView

## introduction

![](images/GUI/treeview.png)
_This screenshot shows an older icon set than the one described below._

The Treeview is the main navigation component of the application. It presents the hierarchical structure of a configuration in a view like the Windows Explorer. By default, the first level items are shown (the root item is not shown, its name is presented in the title bar). Each item in the tree (called a [[Tree item]]) is presented with a [[name|Tree item name]] and an icon. 

The selected item in the Treeview is the active item in the application. This is an important concept, as many functions of the application work on the active tree item. By clicking the right mouse button a pop-up menu can be activated, with a set of menu options that work on this active tree item. The [[Detail pages]] also present information on this active item.

### the prelude container

With Settings > [[GUI options|GUI Options dialog]] > _Show hidden items_ activated, a container named `prelude` shows up among the first-level items of every configuration. It is not part of the configuration and is never written back to it: the GeoDMS adds the standard [[function|Function definition]] definitions it ships in `prelude.dms`, next to the executable, to each loaded tree as a hidden container, so that `sqr`, `rescale`, `MakeDefined` and their kin can be called without configuring them. See [[GeoDMS GUI]], section _the standard prelude_, for what that means for name resolution.

## icons

The icon tells you what kind of item you are looking at and, for [[data item]]s and containers, which default viewer will be used for it. Double-clicking or pressing the Enter key on a selected tree item activates that viewer.

The icons are drawn from a font rather than from bitmaps, so they stay sharp when Windows scales the interface. [[Unit]]s have icons of their own, and the icon an item gets is decided by what the item *is* rather than by which views can be opened on it. A unit with [[subitem]]s is therefore drawn as a unit, not as a container, and the measuring-tape icon marks a [[base unit]] only.

|icon|description|
|----|-----|
| ![](images/GUI/TV_icon_data_item_map.png) |A [[data item]] that can be viewed in a map. This implies the [[domain unit]] of the data item has a geographic relation (see [[how to model]] for [[How to configure a coordinate system]]). Dependent on the geographic domain, the data is visualized in a [[grid]], [[point]], [[arc]] or [[polygon]] layer|
|![](images/GUI/TV_icon_data_item.png) | A data item that cannot be visualised on a map (it has no geographic relation), its default viewer is a table. The icon is one column of the table its [[domain unit]] carries, which is the whole table.
|![](images/GUI/TV_icon_data_item_palette.png) | A data item that contains a palette (a set of colour values, corresponding to a [[classification]]) or a set of class breaks.
|![](images/GUI/TV_icon_container.png) | A [[container]], not containing data items as direct [[subitem]]s -- **also when it has no subitems at all**.
|![](images/GUI/TV_icon_container_table.png) | A container, containing data items as direct subitems, whose default viewer is a table. 
|![](images/GUI/TV_icon_template.png) | A [[template]] definition.
|![](images/GUI/TV_icon_function.png) | A `function` definition. A function body is inert like a template body, so the icon is the template box, carrying a letter that tells the two apart.
|![](images/GUI/TV_icon_unit_grid_domain.png) | A **grid domain**: a [[domain unit]] over a two-dimensional value type such as `spoint` or `upoint`. |
|![](images/GUI/TV_icon_unit_domain.png) | Any other domain unit, i.e. a countable unit such as `unit<uint32>`. It is drawn as the whole table, the attributes over it being its columns. |
|![](images/GUI/TV_icon_unit_base.png) | A **base unit**: a unit whose metric is a single symbol, as `BaseUnit(symbol, valuetype)` yields. A unit that declares a *projected* [[SpatialReference]] in metres gets this icon too -- see below. |
|![](images/GUI/TV_icon_unit_values.png) | Any other [[values unit]], i.e. one whose metric is derived (`m/s`, `1000 * m`) or absent. A two-dimensional *coordinate* unit such as `unit<fpoint> rdc` is one of these, not a grid domain: it is not countable. |

Items within a template are drawn in grey.

The [[Main menu]] and the title bars of the view windows draw their icons from this same set. A tree icon and a menu icon say different things, though: this one says what an item *is*, while a menu icon says which view that entry opens.

### why a coordinate unit can show the measuring tape

A unit that declares a projected coordinate reference system measured in metres carries the metric `m`, and is therefore drawn as the base unit it is -- with the compass badge beside it, since it is also georeferenced:

```
unit<fpoint> rdc_base : SpatialReference = "EPSG:28992";   // measuring tape + compass
```

That metric is what makes `area(geom, m2)` work over such a chain. A geographic CRS such as `EPSG:4326` is measured in degrees and deliberately carries no metric, so it shows the values-unit icon instead. A unit *derived* from a CRS-bearing one, such as `range(rdc_base, …)` or `gridset(rdc, …)`, carries the projection rather than the metric, so it keeps its own icon and inherits only the compass.

## colours
The TreeView uses text colours, background colours and status badges to show where the data of an item comes from, the state of its calculation and the outcome of its integrity checks.

#### Text Colour: Data Provenance
The colour of the tree item name indicates the origin of the data:

| Color | Description |
| :--- | :--- |
| **Canal Green** | **Source data**: Data loaded from external files or databases. |
| **Black** | **Calculated data**: Data generated by expressions within the GeoDMS. |
| **Purple** | **Template definitions**: Items where data depends on the specific instantiation of a template. |

---

#### Background Colour: Calculation State
The background colour represents the current status of the calculation process and the application's "interest" in the item:

| Color | Status | Description |
| :---: | :--- | :--- |
| **White** | **Idle** | Not calculated and not requested (no current interest). |
| **Yellow** | **Pending** | Not yet calculated, but currently requested by a view or process. |
| **Green** | **Available** | Calculated/updated and currently available for data retrieval. |
| **Blue** | **Standby** | Available for use, but no longer actively requested. Kept in memory for potential future use. |
| **Red** | **Error** | Calculation failed (syntax error, calculation error, or data-read error). No data available. |

The application decides when tree items are updated: when a view on a data item is requested, the tree items that it needs are updated first, and then the results are presented. How long a result stays available after that is described on [[calculation cache]].

Settings > [[GUI options|GUI Options dialog]], section TreeView, _Show state colors_ switches the state colours on or off.

---

#### the active item

The active tree item, the item that the [[Detail pages]] describe and that every menu option acts on, is marked by tinting its background colour with the selection colour of the desktop theme and, while the TreeView has the keyboard focus, by a dotted caret drawn around it. The tint stays, weaker, when the keyboard focus is elsewhere, so after a click in a [[Map View]], a [[Table View]] or the [[Eventlog]] the TreeView still shows which item the Detail pages describe.

| situation | how the item is drawn |
| :--- | :--- |
| active item, the TreeView has the keyboard focus | its state colour, tinted with the theme's selection colour, and a dotted caret around the item |
| active item, the keyboard focus is elsewhere | the same tint, weaker, and no caret |
| item under the mouse pointer | a dashed outline |

The state colour is *tinted* rather than replaced, because a full selection fill would hide the calculation state that the background colour stands for. Where a state colour happens to be the selection colour itself -- a blue *standby* item under the default Windows theme -- the tint is lightened or darkened instead, so that an active item never ends up looking like an inactive one.

The colours are taken from the desktop theme rather than being fixed, so they follow the accent colour and dark mode, with Settings > [[GUI options|GUI Options dialog]] > _Follow OS layout_ either on or off. On a machine on which GeoDMS has never run, that option is off.

---

#### Status Badges
Small icons (badges) provide additional context regarding data integrity and storage status.

##### 1. Validation Badges (Integrity)
These badges indicate the results of configured **integrity checks**:

* **Red Cross**: The integrity check failed on this specific item.
* **Orange Cross**: An integrity check failed somewhere in the supply chain (upstream) of this item.
* **Green Checkmark**: The integrity check for this item passed successfully.
* **Green Ring**: All integrity checks in the supply chain passed successfully.
* **Three Dots (...)**: Integrity checks exist in the supply chain, but not all have been evaluated yet.

##### 2. Storage & Database Badges
These badges indicate the status of data persistence and external access:

**Diskette Icons (Data Targets)**
* **Grey Diskette**: A data target is configured, but the data has not been saved yet.
* **Black Diskette**: Data is successfully saved (**Committed**).
* **Red Diskette**: A write error occurred while trying to save the data.

**Database Icons (Data Sources)**
* **Grey DB**: Data is available to be read but has not been accessed yet.
* **Black DB**: Data has been successfully read from the source.
* **Red DB**: A read error occurred while accessing the external data source.

##### 3. Spatial Reference Badge

![](images/GUI/TV_badge_spatial_reference.png) A compass next to the name of a unit means the unit is in a coordinate reference system: it either declares a [[SpatialReference]] of its own, or inherits one through its projection, so a `gridset()` over a CRS-bearing coordinate unit carries the compass as well. Hovering the item shows which CRS it is.

Unlike the badges above this one says nothing about a state; it is a property of the unit. It is a badge rather than part of the icon because being georeferenced is independent of what the unit is: both a grid domain and an `fpoint` coordinate unit can carry a CRS, and each keeps its own icon.

## pop-up/context menu
![](images/GUI/popupmenu.png)

With a right mouse click, a pop-up menu can be requested for actions on the active tree item. This menu contains the following options, some options are only available for data items or for items with the status: failed. In the screenshot the item right-clicked is a polygon attribute, so the chart options are disabled: a chart needs numeric or boolean values.

- **[[Export primary data]]** : exports the contents of the active data item (or the subitems of a container) with the export dialog.
- **Step up to FailReason**: if a data item is failed, this option activates the first failed supplier. 
- **Run up to Causa Prima (i.e. repeated Step up)**: if a data item is failed, the GeoDMS tries to find the item for which the first error occurs.

  Both options, and the F2 key of _Step up to FailReason_, also work on an item that did not fail itself but whose failure comes from a container above it: the search for the cause includes the ancestors of the active item, so a failure inherited from a parent container can be followed from the item where it is noticed.

- **Open in Editor**: Opens the current item in the [[Configuration File Editor]] as configured in the Settings > Local machine options dialog, section Configuration File Editor.  
- **Update TreeItem**: update the tree item, without showing the result in a view. The process is visualized with a process scheme. 
- **Update SubTree**: update the tree item and all it's subitems, without showing the result in a view. The process is visualized with a process scheme. 
- **Code Analysis**: Four options to find out if the item configured is used in calculating results
  - _set source_: set the item as source item to be analysed
  - _set target_: set the item as target item for the calculation process 
  - _add target_: add the item as target item for the calculation process
  - _clear target_: clear the item as target item for the calculation process
- _Default View_: calculate the results and use the default view to present them. The entry carries the icon of the view that it opens on this item, the same icon as the _Table View_ or the _Map View_ entry below it.
- **Table View**: calculate the results and present the results in a table view
- **Map View**: calculate the results and present the results in a map view
- **Statistics**: calculate the results and present the results in a statistics window
- _Histogram Chart_, _Scatter Chart_, _Line Chart_, _Bar Chart_, _Pie Chart_: calculate the results and present them as a chart, the _Pie Chart_ as the parts of a total. Each entry has an icon of its own, and so does the window it opens; see [[Main menu]], section View, for what each of them draws.

The nine view entries above are the entries of the View menu of the [[Main menu]]; here they act on the tree item you right-click, and each is named after the view it opens.
