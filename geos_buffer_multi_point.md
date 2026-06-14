*[Geometric functions](Geometric-functions) > geos_buffer_multi_point*

## syntax

* geos_buffer_multi_point(*multipoint_data_item*, *buffer_distance*, *nrPointsInCircle*)

## description

geos_buffer_multi_point(*multipoint_data_item*, *buffer_distance*, *nrPointsInCircle*) creates a buffer polygon around each coordinate of the *multipoint_data_item*. The result is a polygon data item with the same domain as the *multipoint_data_item*.

The *buffer_distance* is a [Float64](Float64) value that specifies the radius of the buffer in the units of the [coordinate system](Coordinate-system) of the *multipoint_data_item*.

The *nrPointsInCircle* is a [UInt8](UInt8) value that specifies the number of points used to approximate the circle per source point. A higher value results in a smoother buffer but increases computation time. The minimum value is 3.

The *geos_* prefix of the function name indicates that the implementation of the operator uses [geos](geos).

## applies to

* [attribute](Attribute) *multipoint_data_item* with a point [value type](Value-type) and multipoint [composition](Composition)
* [parameter](Parameter) *buffer_distance* with a [Float64](Float64) value type
* [parameter](Parameter) *nrPointsInCircle* with a [UInt8](UInt8) value type

## changed restriction

Since version 20.2.0 the first argument is expected to have **multipoint** [composition](Composition). Passing an **arc** or **polygon** attribute is deprecated: it still works but produces a deprecation warning, and is slated to become an error in a future major version. Construct genuine multipoint geometry with [points2multi_point](Points2sequence). Before 20.2.0 this operator accepted arc or polygon geometry (their coordinates were treated as a set of points).

## conditions

1. *buffer_distance* must be a positive value.
2. *nrPointsInCircle* must be at least 3.

## since version

7.202

## example

```
attribute<fpoint> points          (road, multipoint) := points2multi_point(point, Sequence_rel, ordinal);
attribute<fpoint> buffer_geometry (road)             := geos_buffer_multi_point(points, 50.0, 8b);
```

## see also

* [geos_buffer_point](geos_buffer_point)
* [geos_buffer_linestring](geos_buffer_linestring)
* [geos_buffer_multi_polygon](geos_buffer_multi_polygon)
* [bg_buffer_multi_point](Bg_buffer_multi_point)
* [bp_buffer_multi_point](bp_buffer_multi_point)
* [cgal_buffer_multi_point](cgal_buffer_multi_point)
* [points2multi_point](Points2sequence) - construct multipoint geometry

*GeoDMS ©[Object Vision BV](https://objectvision.nl/). Source code distributed under [GNU GPL-3](https://github.com/ObjectVision/GeoDMS/blob/v14/license.txt). Documentation distributed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.en).*
