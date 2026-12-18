*[[Geometric functions]] bg_buffer_multi_point*

![](images/Bg_buffer_multi_point.png)

## syntax

- bg_buffer_multi_point(*multipoint_data_item*, *size*, *nr_angles*)

## definition

bg_buffer_multi_point(*multipoint_data_item*, *size*, *nr_angles*) results in a multi [[polygon]] [[data item]] with buffer circles around each coordinate in the *multipoint_data_item*. The resulting data item has the same [[domain unit]] as the *multipoint_data_item*.

The *size* argument indicates the buffer circle size.

The *nr_angles* argument indicates how many angles are used to make the buffer circles. More angles result in smoother circles but also in more data.

The *bg_* prefix of the function name indicates that the implementation of the operator uses [boost geometry](https://www.boost.org/doc/libs/1_80_0/libs/geometry/doc/html/index.html)
library, more specifically, the [buffer](https://www.boost.org/doc/libs/1_80_0/libs/geometry/doc/html/geometry/reference/algorithms/buffer/buffer_4.html)
function.

## applies to

- [[attribute]] *multipoint_data_item* with a point [[value type]] and [[composition type|composition]] multipoint
- [[data item]] *size* with a [[float64]] value type: a parameter, or an attribute with one value per element
- [[data item]] *nr_angles* with a [[uint8]] value type: a parameter, or an attribute with one value per element

## arc or polygon geometry as first argument

The first argument has [[composition type|composition]] multipoint. An arc or polygon attribute as first argument is deprecated: it works, with a deprecation warning, and GeoDMS 25 will refuse it. Make multipoint geometry with [[points2multi_point]].

## since version

7.413

## example

```
attribute<fpoint> points   (district, multipoint) := points2multi_point(point, Sequence_rel, ordinal);
attribute<fpoint> buffer_circles (district, polygon) := bg_buffer_multi_point(points, 10.0, 16b);
```

More examples of buffer functions are on the page [[Buffer processing|buffer processing example]].

## see also

- [[bg_buffer_point]]
- [[bg_buffer_linestring]]
- [[bg_buffer_multi_polygon]]
- [[geos_buffer_multi_point]]
- [[bp_buffer_multi_point]]
- [[cgal_buffer_multi_point]]
- [[points2sequence|points2multi_point]], which makes multipoint geometry