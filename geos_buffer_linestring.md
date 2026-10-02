*[Geometric functions](Geometric-functions) > geos_buffer_linestring*

## syntax

* geos_buffer_linestring(*arc_data_item*, *buffer_distance*, *nrPointsInCircle*)

## description

geos_buffer_linestring(*arc_data_item*, *buffer_distance*, *nrPointsInCircle*) creates a buffer polygon around each arc (linestring) in the *arc_data_item*. The result is a polygon data item with the same domain as the *arc_data_item*.

The *buffer_distance* is a [Float64](Float64) value that specifies the width of the buffer (on each side of the line) in the units of the [coordinate system](Coordinate-system).

The *nrPointsInCircle* is a [UInt8](UInt8) value that specifies the number of points used to approximate rounded end-caps and corner joins. A higher value results in a smoother buffer but increases computation time. The minimum value is 3.

**Since GeoDMS 20.22.0** an arc without points, as a null shape record or a selection easily gives, results in an empty polygon. Before, such an arc crashed the application with an access violation.

The *geos_* prefix of the function name indicates that the implementation of the operator uses [geos](https://libgeos.org/).

## applies to

* [attribute](Attribute) *arc_data_item* with a point [value type](Value-type) and arc [composition](Composition)
* [parameter](Parameter) *buffer_distance* with a [Float64](Float64) value type
* [parameter](Parameter) *nrPointsInCircle* with a [UInt8](UInt8) value type

## conditions

1. The [composition type](Composition) of the *arc_data_item* needs to be arc.
2. *buffer_distance* must be a positive value.
3. *nrPointsInCircle* must be at least 3.

## since version



## example

```
attribute<dpoint> buffer_geometry (road) := geos_buffer_linestring(road/geometry, 25d, 8b);
```

## see also

* [geos_buffer](geos_buffer) - picks the buffer variant by composition
* [geos_buffer_point](geos_buffer_point)
* [geos_buffer_multi_point](geos_buffer_multi_point)
* [geos_buffer_multi_polygon](geos_buffer_multi_polygon)
* [bg_buffer_linestring](Bg_buffer_linestring)

*GeoDMS ©[Object Vision BV](https://objectvision.nl/). Source code distributed under [GNU GPL-3](https://github.com/ObjectVision/GeoDMS/blob/v14/license.txt). Documentation distributed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.en).*
