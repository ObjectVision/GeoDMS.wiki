*[Geometric functions](Geometric-functions) > cgal_buffer_multi_point*

## syntax

* cgal_buffer_multi_point(*arc/polygon_data_item*, *size*, *nr_angles*)

## description

cgal_buffer_multi_point(*arc/polygon_data_item*, *size*, *nr_angles*) results in a multi [polygon](polygon) [data item](Data-item) with buffer circles around each coordinate in the *arc/polygon_data_item*. The resulting data item has the same [domain unit](Domain-unit) as the *arc/polygon_data_item*.

The *size* argument indicates the buffer circle size (radius) in the units of the [coordinate system](Coordinate-system).

The *nr_angles* argument indicates how many angles are used to make the buffer circles. More angles result in smoother circles but also in more data.

The *cgal_* prefix of the function name indicates that the implementation of the operator uses [CGAL](cgal), which provides exact predicates and exact constructions for maximum numerical precision.

## applies to

* [attribute](Attribute) *arc/polygon_data_item* with a point [value type](Value-type) and [composition type](Composition) arc or polygon
* [data item](Data-item) *size* with a [Float64](Float64) value type
* [data item](Data-item) *nr_angles* with a [UInt8](UInt8) value type

## conditions

1. *size* must be a positive value.
2. *nr_angles* must be at least 3.

## since version

14.0

## example

```
attribute<dpoint> buffer_circles (polygon, district) := cgal_buffer_multi_point(district/geometry, 10.0, 16b);
```

More examples of buffer functions can be found here: [[Buffer processing example]]

## see also

* [cgal_buffer_point](cgal_buffer_point)
* [cgal_buffer_linestring](cgal_buffer_linestring)
* [geos_buffer_multi_point](geos_buffer_multi_point)
* [bg_buffer_multi_point](Bg_buffer_multi_point)

