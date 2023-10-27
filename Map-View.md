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

Layers use to present data related to a [[geographic domain|geographic grid domain]]. Such a domain can be visualised in a map view with grid cells (for [[grid domains|Grid Domain]]), polygons, arcs or points  (for [[one-dimensional domains|One dimensional domain]]) as in the following examples:

[[images/GUI/layer_types.png]]

### background layers

A reference grid layer can be configured as a background layer. This means in all map views this layer is visualized automatically when the view is created (see the modeler’s guide for how to configure a default layer)