*[Geometric functions](Geometric-functions) > bp_buffer_multi_polygon*

> **REMOVED**: this operator name was registered but never implemented - calling it resulted in *There is no implemented operator for operator name ...* - and the name was removed in GeoDMS 20.13.0 (see [issue 1177](https://github.com/ObjectVision/GeoDMS/issues/1177)). Use [bg_buffer_multi_polygon](Bg_buffer_multi_polygon) or [geos_buffer_multi_polygon](geos_buffer_multi_polygon) instead; both accept float coordinates as well. The description below is kept for reference only.

## syntax

* bp_buffer_multi_polygon(*polygon_data_item*, *buffer_distance*, *nrPointsInCircle*)

## description

bp_buffer_multi_polygon(*polygon_data_item*, *buffer_distance*, *nrPointsInCircle*) creates a buffer polygon around each multi polygon in the *polygon_data_item*. The result is a polygon data item with the same domain as the *polygon_data_item*.

The *buffer_distance* is a value that specifies the width of the buffer in the units of the [coordinate system](Coordinate-system). Positive values create an outward buffer (inflate), negative values create an inward buffer (deflate).

The *nrPointsInCircle* is a [UInt8](UInt8) value that specifies the number of points used to approximate rounded corners. A higher value results in a smoother buffer but increases computation time. The minimum value is 3.

The *bp_* prefix of the function name indicates that the implementation of the operator uses the [Boost Polygon](boost-polygon) library, which requires integer coordinates.

## applies to

* [attribute](Attribute) *polygon_data_item* with a polygon [value type](Value-type) with integer coordinates ([ipoint](Ipoint) or [spoint](Spoint))
* [parameter](Parameter) *buffer_distance* with an integer value type
* [parameter](Parameter) *nrPointsInCircle* with a [UInt8](UInt8) value type

## conditions

1. The [composition type](Composition) of the *polygon_data_item* needs to be polygon.
2. The polygon data item must have a point value type with integer coordinates (ipoint or spoint).
3. *nrPointsInCircle* must be at least 3.

This function results in problems for (integer) coordinates larger than 2^25 (after translation where the first point is moved to (0, 0)). If your integer coordinates, for instance, represent mm, 2^25[mm] = about 33 [km]. We advise you to keep the size of your integer coordinates for polygons limited.

## since version

15.6.0

## example

```
attribute<ipoint> buffered_geometry (polygon, district) := bp_buffer_multi_polygon(district/geometry, 100i, 8b);
```

More examples of buffer functions can be found here: [[Buffer processing example]]

## see also

* [bp_buffer_linestring](bp_buffer_linestring)
* [geos_buffer_multi_polygon](geos_buffer_multi_polygon)
* [bg_buffer_multi_polygon](Bg_buffer_multi_polygon)
* [polygon inflated](Polygon-inflated)
* [polygon deflated](Polygon-deflated)

