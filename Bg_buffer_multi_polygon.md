*[[Geometric functions]] bg_buffer_multi_polygon*

![](images/Bg_buffer_multi_polygon.png)

## syntax
- bg_buffer_multi_polygon(*polygon_data_item*, *size*, *nr_angles*)

## definition

bg_buffer_multi_polygon(*polygon_data_item*, *size*, *nr_angles*) results in a [[polygon]] [[data item]] with buffer polygons around each polygon in the *polygon_data_item*. The resulting data item has the same [[domain unit]] as the *polygon_data_item*.

The *size* argument indicates the buffer size, which must be a single Float64 value or a Float64 attribute with the same domain as the *polygon_data_item*.

The *nr_angles* argument indicates how many angles are used to make the buffer angles, which must be a single UInt8 value or a UInt8 attribute with the same domain as the *polygon_data_item*.
More angles result in smoother circles but also in more data.

The *bg_* prefix of the function name indicates that the implementation of the operator uses [boost geometry](https://www.boost.org/doc/libs/1_80_0/libs/geometry/doc/html/index.html) library, more specifically, the
[buffer](https://www.boost.org/doc/libs/1_80_0/libs/geometry/doc/html/geometry/reference/algorithms/buffer/buffer_4.html) function.

A variant _bg_buffer_single_polygon_ with the same signature can be used to buffer single polygons.

## description

The bg_buffer_multi_polygon function can be used as alternative for the [[polygon inflated]] and [[polygon deflated]] functions. The
bg_buffer_multi_polygon is much faster, but for complex polygons it might be less accurate.

- Use a positive *size* argument to increase polygons (outer rings including islands are increased, inner rings (lakes) are decreased).
- Use a negative *size* argument to decrease polygons (outer rings including islands are decreased, inner rings (lakes) are increased).

If only the buffer polygon without the original polygon is needed, use the [[sub (difference)]] function to cut out the original polygon from the result of the bg_buffer_multi_polygon function.

The bg_buffer_multi_polygon does not always work correctly with holes and lakes if polygon geometries are not valid. If self-interactions occur in polygons we noticed unexpected results. 

We advise to use e.g. QGis to check the validity of your polygons before applying the bg_buffer_multi_polygon function. Within the GeoDMS you can use the [[Mul (polygon intersection)]] function (first and second argument are the same) to clean your polygon topology. 

If that does not solve the issue, we advise to first use the [[split_polygon]] function to make a set with single polygons first and perform the bg_buffer_multi_polygon function on the single polygons. 

## applies to

- [[attribute]] *polygon_data_item* with a point [[value type]] and a [[composition type|composition]] polygon.
- [[data item]] *size* with a [[float64]] value type: a parameter, or an attribute with one value per element
- [[data item]] *nr_angles* with a [[uint8]] value type: a parameter, or an attribute with one value per element

## since version

8.031; *size* and *nr_angles* as attributes since 14.11.2

## performance

O(n * k * a) where n = number of polygons, k = average vertices per polygon, and a = nr_angles. Each vertex generates approximately *nr_angles* new vertices for the buffer. Larger *nr_angles* values increase both precision and computation time.

## example
```
attribute<fpoint> polygon_buffer (polygon, district) := bg_buffer_multi_polygon(polyset/geometry, 10.0, 16b);
```

more examples of buffer functions can be found here: [[Buffer processing|Buffer processing example]]

## see also

- [[bg_buffer_point]]
- [[bg_buffer_linestring]]
- [[bg_buffer_multi_point]]
- [[minkowski_sum]] - *a buffer is the Minkowski sum with a disc; use minkowski_sum when the kernel is a specific or anisotropic shape rather than a circle*
- [[minkowski_difference]]