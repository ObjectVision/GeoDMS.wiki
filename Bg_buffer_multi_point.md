*[[Geometric functions]] bg_buffer_multi_point*

[[images/Bg_buffer_multi_point.png]]

## syntax

- bg_buffer_multi_point(*arc/polygon_data_item*, *size*, *nr_angles*)

## definition

bg_buffer_multi_point(*arc/polygon_data_item*, *size*, *nr_angles*) results in a multi [[polygon]] [[data item]] with <B>buffer circles around each coordinate</B> in the *arc/polygon_data_item*. The resulting data item has the same [[domain unit]] as the *arc/polygon_data_item*.

The *size* arguments indicate the buffer circle size.

The *nr_angles* arguments indicate how many angles are used to make the buffer circles. More angles result in smoother circles but also in more data.

The *bg_* prefix of the function name indicates that the implementation of the operator uses [boost geometry](https://www.boost.org/doc/libs/1_80_0/libs/geometry/doc/html/index.html)
library, more specifically, the [buffer](https://www.boost.org/doc/libs/1_80_0/libs/geometry/doc/html/geometry/reference/algorithms/buffer/buffer_4.html)
function.

## applies to

- [[attribute]] *arc/polygon_data_item* with a point [[value type]] and [[composition type|composition]] arc or polygon
- [[data item]] *size* with a [[float64]] value type (until version 14.11.2 argument *size* could only be a parameter)
- [[data item]] *nr_angles* with a [[uint8]] value type (until version 14.11.2 argument *nr_angles* could only be a parameter)

## since version

7.413

## example

```
attribute<fpoint> buffer_circles (polygon, district) := bg_buffer_multi_point(district/geometry, 10.0, 16b);
```

more examples of buffer functions can be found here: [[Buffer processing|buffer processing example]]

## see also

- [[bg_buffer_point]]
- [[bg_buffer_linestring]]
- [[bg_buffer_multi_polygon]]