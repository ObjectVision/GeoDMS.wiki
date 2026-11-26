The SpatialReference [[property]] is used to configure a [[coordinate unit|How to configure a coordinate system]].

By configuring this property, the GeoDMS becomes aware of the coordinate system and how to interpret the values.
With GDAL it is easy to [[convert]] coordinates between coordinate systems.
 
In a GeoDMS Map view only coordinates of one coordinate system can be combined. If an EPSG code is configured, it is shown in the title of the Map View in which these coordinates are used. If it is not configured and no [[Label property|Property]] stands in for it, that title says _MapView No SpatialReference_; see [[Map View]].

The [[TreeView]] marks every unit that is in a coordinate reference system with a compass badge next to its name, whether the unit declares the SpatialReference itself or inherits it through its projection; hovering the item shows the CRS.

The unit property Format, which some old configurations use for the same purpose, is not recognised: a configuration with `Format = "EPSG:28992"` stops while it is read, with *Unknown property 'Format'*. Write SpatialReference instead.

## since version

8.7.0

## example
The following example shows how to configure the Dutch coordinate system ([Rijksdriehoekmeting](https://nl.wikipedia.org/wiki/Rijksdriehoekscoördinaten)):

```
unit<float32> m := BaseUnit('m', float32);
unit<fpoint> point_rd_base: SpatialReference = "EPSG:28992"; 
```