*[Geometric functions](Geometric-functions) > geos_buffer_point*

## syntax

* geos_buffer_point(*point_data_item*, *buffer_distance*, *nrPointsInCircle*)

## description

geos_buffer_point(*point_data_item*, *buffer_distance*, *nrPointsInCircle*) creates a buffer polygon around each point in the *point_data_item*. The result is a polygon data item with the same domain as the *point_data_item*.

The *buffer_distance* is a [Float64](Float64) value that specifies the radius of the buffer in the units of the [coordinate system](Coordinate-system) of the *point_data_item*.

The *nrPointsInCircle* is a [UInt8](UInt8) value that specifies the number of points used to approximate the circle. A higher value results in a smoother circle but increases computation time. The minimum value is 3.

The *geos_* prefix of the function name indicates that the implementation of the operator uses [geos](https://libgeos.org/).

## applies to

* [attribute](Attribute) *point_data_item* with a point [value type](Value-type)
* [parameter](Parameter) *buffer_distance* with a [Float64](Float64) value type
* [parameter](Parameter) *nrPointsInCircle* with a [UInt8](UInt8) value type

## conditions

1. The [composition type](Composition) of the *point_data_item* needs to be point.
2. *buffer_distance* must be a positive value.
3. *nrPointsInCircle* must be at least 3.

## since version

7.202

## example

```
attribute<fpoint> buffer_geometry (address) := geos_buffer_point(address/geometry, 100.0, 16b);
```

## see also

* [geos_buffer_multi_point](geos_buffer_multi_point)
* [geos_buffer_linestring](geos_buffer_linestring)
* [geos_buffer_multi_polygon](geos_buffer_multi_polygon)
* [bg_buffer_point](Bg_buffer_point)

*GeoDMS ©[Object Vision BV](https://objectvision.nl/). Source code distributed under [GNU GPL-3](https://github.com/ObjectVision/GeoDMS/blob/v14/license.txt). Documentation distributed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.en).*
