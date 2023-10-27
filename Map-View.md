_[[User Guide GeoDMS GUI]]_ - map view

## introduction

The map view presents [[data items|data item]] that can be geographically located. Each map view has a [projection](https://en.wikipedia.org/wiki/Map_projection), indicating a coordinate system. For instance in Dutch applications usually the "[Rijks Driehoek (RD)](https://nl.wikipedia.org/wiki/Rijksdriehoeksco%C3%B6rdinaten)" coordinate system is used. [EPSG](https://en.wikipedia.org/wiki/EPSG_Geodetic_Parameter_Dataset) codes are used as identifiers for the most common coordinate systems. The EPSG code is shown in the title of each map view, if configured as [[SpatialReference]] [[property]] for the base unit of the [[coordinate system|How to configure a coordinate system]].

A map view consists of layers, each layer is related to one or more data items. All geographically related data items using the same projection can be combined in the same map view window. They can also be opened in multiple separate map views. The number of opened map views is not limited.

## activate map view  

To view data in a map view, first activate a [[tree item|Tree Item]] that can be geographically related (indicated with a map icon [[images/GUI/TV_globe.bmp]]). 

A new map can be created or a layer can be added to an existing map by activating one of the following actions listed in the table. 

|action|no active map view|active map view|
|------|------------------|----------------|
|**double click** on active item|new map window|added to active map view with same coordinate system|
|main/pop-up menu option **default view**|new map window|added to active map view with same coordinate system|
|main/pop-up menu option **map view**|new map window|new map window| 
|**Ctrl-M** on active item|new map window|new map window| 
|**drag and drop** to view|new map window|added to active map view with same coordinate system| 

## layers
A map view consists of one or multiple layers, with coordinates expressed in the same coordinate system.

In the GeoDMS a distinction can be made in the following layer types:

### data layers

Layers use to present data related to a [[geographic domain|geographic grid domain]]. Such a domain can be visualised in a map view with [[grid cells|grid]] (for [[grid domains|Grid Domain]]), [[polygons|polygon]], [[arcs|arc]] or [[points|point]]  (for [[one-dimensional domains|One dimensional domain]]) as in the following example:

[[images/GUI/layer_types.png]]<br>
_examples of data layers with grid, polygons, arcs and points data_

In these layers, the grid cell, polygons, arcs and/or points are visualized with one or multiple [[visualization styles|Visualisation Style]] (colors, symbols, size etc.). The possible styles are dependent on the layer type.

[[Numeric|Numerical]] data items often need to be classified to be visualized as layer. [[Classification schemes|Classification]] can be configured, or a default scheme is made when the data is requested in a map view.    

A specific type of a data layer is the **label layer**. Text labels can be used for polygon and point layers, see example: 

[[images/GUI/layer_label.png]]<br>
_examples of label data layers for polygon and point data_

### background layers

A [[background layer]] is visualized automatically when a view for the coordinate system for which this layer is configured is created. The background layer is used as a reference and is usually a WMTS layer. 

### active layer

[[images/GUI/layer_active.png]]<br>

Each map view has one active layer, shown in the title of the map view. The active layer is the layer on which the layer-specific (toolbar) functions are executed. A layer can be activated from the legend. In this legend the active layer is indicated by a blue background color in the title as in the figure.

The user can switch between active layers by clicking on the layer title. By default, the last layer added to the map view becomes the active layer.
