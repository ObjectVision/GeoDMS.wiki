*[Geometric functions](Geometric-functions) > cgal_buffer_linestring*

## syntax

* cgal_buffer_linestring(*arc_data_item*, *buffer_distance*, *nrPointsInCircle*)

## description

cgal_buffer_linestring(*arc_data_item*, *buffer_distance*, *nrPointsInCircle*) creates a buffer polygon around each arc (linestring) in the *arc_data_item*. The result is a polygon data item with the same domain as the *arc_data_item*.

The *buffer_distance* is a [Float64](Float64) value that specifies the width of the buffer (on each side of the line) in the units of the [coordinate system](Coordinate-system).

The *nrPointsInCircle* is a [UInt8](UInt8) value that specifies the number of points used to approximate rounded end-caps and corner joins. A higher value results in a smoother buffer but increases computation time. The minimum value is 3.

The *cgal_* prefix of the function name indicates that the implementation of the operator uses [CGAL](cgal), which provides exact predicates and exact constructions for maximum numerical precision.

## applies to

* [attribute](Attribute) *arc_data_item* with a point [value type](Value-type) and arc [composition](Composition)
* [parameter](Parameter) *buffer_distance* with a [Float64](Float64) value type
* [parameter](Parameter) *nrPointsInCircle* with a [UInt8](UInt8) value type

## conditions

1. The [composition type](Composition) of the *arc_data_item* needs to be arc.
2. *buffer_distance* must be a positive value.
3. *nrPointsInCircle* must be at least 3.

## since version

14.0

## example

```
attribute<dpoint> buffer_geometry (road) := cgal_buffer_linestring(road/geometry, 25.0, 8b);
```

## see also

* [cgal_buffer_point](cgal_buffer_point)
* [cgal_buffer_multi_point](cgal_buffer_multi_point)
* [geos_buffer_linestring](geos_buffer_linestring)
* [bg_buffer_linestring](Bg_buffer_linestring)
* [bp_buffer_linestring](bp_buffer_linestring)

