_[[User Guide GeoDMS GUI]]_ - [[map view|Map View]] layers

## layers
A map view consists of one or more layers. Their coordinates are expressed in the same coordinate system.

The GeoDMS distinguishes the following layer types:

## geodms data layers

These layers show data related to a [[geographic domain|geographic grid domain]]. A map view can show such a domain with:

- [[grid cells|grid]] (for [[grid domains|Grid Domain]]);
- [[polygons|polygon]], [[arcs|arc]] or [[points|point]]  (for [[one-dimensional domains|One dimensional domain]]).

See the following example:

![](images/GUI/layer_types.png)<br>
_examples of data layers with grid, polygons, arcs and points data_

These layers draw the grid cells, polygons, arcs and/or points with one or more [[visualization styles|Visualisation Style]] (colors, symbols, size etc.). The possible styles depend on the layer type.

There are the following kinds of data layers:

### geographic layers
A map view can directly draw [[Feature attributes|Feature attribute]] of [[one dimensional domains|One dimensional domain]], with a default or preconfigured [[visualisation style]].  

### thematic layers 
Thematic layers show a theme in a map, usually a numeric data item. For [[numeric|Numeric data type]] data, there is a difference between [[numerical]] and [[categorical]] data:

- Categorical data can often be shown directly, with a [[visualisation style]] for each category/class (default or preconfigured).
- Numerical data first needs to be classified into a limited set of classes. This classification, and its visualisation styles, can also be preconfigured, or a default [[classification scheme|Default classification scheme]]. 

The [[Classification]] section explains how to configure a classification scheme. 

The GUI also contains a [[Classification and Palette editor]] to edit class breaks and color visualisation styles.

### label layers
[[String]] data items with [[point]] or [[polygon]] as feature type are shown as a label layer by default. See the example:

![](images/GUI/layer_label.png)<br>
_examples of label data layers for polygon and point data_

You can also show numeric values for these feature types as a label layer. Use the legend menu of the numeric layer, option Select Sublayer > Label > Visible. 

Label layers are not (yet) implemented for [[arc]] and [[grid]] layers. String data items of an arc layer are shown as a geographic layer. 

## background layers

When you create a view for a coordinate system, the [[background layer]] configured for that coordinate system is shown automatically. The background layer serves as a reference and is usually a WMTS layer. 

## active layer

![](images/GUI/layer_active.png)<br>

Each map view has one active layer, shown in the title of the map view. The layer-specific (toolbar) functions work on the active layer. You can activate a layer from the legend. In the legend, the title bar of the active layer has the highlight color of the desktop (blue under the default Windows theme), and the part below it is drawn a little darker; see the figure and [[Map View Legend]].

To switch to another active layer, click on its layer title. By default, the last layer added to the map view becomes the active layer.