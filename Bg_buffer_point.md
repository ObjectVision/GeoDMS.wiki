*[[Geometric functions]] bg_buffer_point*

![](images/Bg_buffer_point.png)

## syntax

- bg_buffer_point(*point_data_item*, *size*, *nr_angles*)

## definition

bg_buffer_point(*point_data_item*, *size*, *nr_angles*) results in a [[polygon]] [[data item]] with buffer circles around each point in the *point_data_item*. The resulting data item has the same [[domain unit]] as the *point_data_item*.

The *size* argument indicates the buffer circle size.

The *nr_angles* argument indicates how many angles are used to make the buffer circles. More angles result in smoother circles but also in more data.

The *bg_* prefix of the function name indicates that the implementation of the operator uses [boost geometry](https://www.boost.org/doc/libs/1_80_0/libs/geometry/doc/html/index.html)
library, more specifically, the [buffer](https://www.boost.org/doc/libs/1_80_0/libs/geometry/doc/html/geometry/reference/algorithms/buffer/buffer_4.html) function.

## applies to

- [[data item]] *point_data_item* with a point [[value type]]
- [[data item]] *size* with a [[float64]] value type: a parameter, or an attribute with one value per point
- [[data item]] *nr_angles* with a [[uint8]] value type: a parameter, or an attribute with one value per point

## since version

8.031; *size* and *nr_angles* as attributes since 14.11.2

## performance

O(n * a) where n = number of points and a = nr_angles. Each point generates a circle with approximately *nr_angles* vertices.

## example

```
attribute<fpoint> point_buffer_circles (poly, pointset) := bg_buffer_point(pointset/geometry, 10.0, 16b);
```

more examples of buffer functions can be found here: [[Buffer processing example]]

## see also

- [[bg_buffer_linestring]]
- [[bg_buffer_multi_polygon]]
- [[bg_buffer_multi_point]]