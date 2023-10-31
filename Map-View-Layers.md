_[[User Guide GeoDMS GUI]]_ - [[map view|Map View]] layers

## layers
A map view consists of one or multiple layers, with coordinates expressed in the same coordinate system.

In the GeoDMS a distinction can be made in the following layer types:

## data layers

Layers use to present data related to a [[geographic domain|geographic grid domain]]. Such a domain can be visualised in a map view with [[grid cells|grid]] (for [[grid domains|Grid Domain]]), [[polygons|polygon]], [[arcs|arc]] or [[points|point]]  (for [[one-dimensional domains|One dimensional domain]]) as in the following example:

[[images/GUI/layer_types.png]]<br>
_examples of data layers with grid, polygons, arcs and points data_

In these layers, the grid cell, polygons, arcs and/or points are visualized with one or multiple [[visualization styles|Visualisation Style]] (colors, symbols, size etc.). The possible styles are dependent on the layer type.

The following data layers can be distinguished:

### geographic layers: [[Feature attributes|Feature attribute]] of [[one dimensional domains|One dimensional domain]] can be directly drawn in a mapview, with a default or preconfigured [[visualisation style]].  

### classified numeric data layers: For [[Numeric|Numeric data type]] data items, an important distinction need to be made in [[Numerical]] and [[Categorical]] data. Categorical data can often be directly visualised, with a [[visualisation style]] for each category/class (default or preconfigured). Numerical data need to be classified first in a limited set of classes. Such a classification, and it's visualisation styles, can also be a a percofnigured or a default [[classification scheme]].   

often need to be classified to be visualized as layer. [[Classification schemes|Classification]] can be configured, or a default scheme is made when the data is requested in a map view.

### label layers


* 



2.[[String]] data items A specific type of a data layer is the **label layer**. Text labels can be used for polygon and point layers, see example: 

[[images/GUI/layer_label.png]]<br>
_examples of label data layers for polygon and point data_

## background layers

A [[background layer]] is visualized automatically when a view for the coordinate system for which this layer is configured is created. The background layer is used as a reference and is usually a WMTS layer. 

## active layer

[[images/GUI/layer_active.png]]<br>

Each map view has one active layer, shown in the title of the map view. The active layer is the layer on which the layer-specific (toolbar) functions are executed. A layer can be activated from the legend. In this legend the active layer is indicated by a blue background color in the title as in the figure.

The user can switch between active layers by clicking on the layer title. By default, the last layer added to the map view becomes the active layer.