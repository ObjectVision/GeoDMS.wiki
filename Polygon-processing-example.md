*[[Configuration examples]] Polygon processing*

This script explores different [[polygon]] processing operations, using different shapes like circles, squares and triangles.

## download

- [configuration/data](https://www.geodms.nl/downloads/GeoDMS_Academy/geodms_academy_polygon_20200128.zip)

## concepts

- configuring shapes like circles, squares and triangles
- polygon operations
- [reprojections](https://en.wikipedia.org/wiki/Map_projection)

## functions

- [[Union_polygon (dissolve)]]
- [[Partitioned_union_polygon (dissolve by attribute)]]
- [[Mul (overlap)]]
- [[sub (difference)]]
- [[polygon_connectivity]]
- [[points2sequence]]
- [[Polygon inflated]]
- [[Polygon deflated]]
- [[overlay_polygon (intersect)]] - *domain unit with the intersecting part of each polygon*
- [[split_polygon]] - *domain unit with all single polygons*
- [[split_partitioned_union_polygon]] - *combination of [[split_polygon]] and [[partitioned_union_polygon|partitioned_union_polygon (dissolve by attribute)]]*
- [[union_polygon (dissolve)]] - *remove lines of adjacent polygons*
- [[partitioned_union_polygon (dissolve by attribute)]] -  *remove lines of adjacent polygons, grouped by a relation*

Test:
- [[split_union_polygon]]
- [[bg_buffer_linestring]]
- [[bg_buffer_multi_point]]
- [[bg_buffer_multi_polygon]]
- [[bg_buffer_point]]
- [[bg_buffer_polygon]]
- [[bg_intersect]]
- [[bg_simplify_linestring]]
- [[bg_simplify_multi_polygon]]
- [[bg_simplify_polygon]]
- [[outer_multi_polygon]]
- [[outer_polygon]]
- [[overlay]]
- [[overlay_polygon]]
- [[overlay32]]
- [[overlay64]]
- [[partitioned_union_polygon]]
- [[partitioned_union_polygon_d16D]]
- [[partitioned_union_polygon_d16D_deflated]]
- [[partitioned_union_polygon_d16D_filtered]]
- [[partitioned_union_polygon_d16D_inflated]]
- [[partitioned_union_polygon_deflated]]
- [[partitioned_union_polygon_deflated_deflated]]
- [[partitioned_union_polygon_deflated_filtered]]
- [[partitioned_union_polygon_deflated_inflated]]
- [[partitioned_union_polygon_filtered]]
- [[partitioned_union_polygon_inflated]]
- [[points2polygon]]
- [[polygon_filtered]]
- [[split_partitioned_union_polygon]]
- [[split_partitioned_union_polygon_deflated]]
- [[split_partitioned_union_polygon_filtered]]
- [[split_polygon]]
- [[split_polygon_deflated]]
- [[split_union_polygon]]
- [[union_polygon]]
- [[union_polygon_filtered]]


What are these?
- [[greedy_alloc]]
- [[greedy_alloc_16]]
- [[potential]]
- [[potentialIpps64]]
- [[potentialPacked]]
- [[potentialRaw64]]
- [[potentialRawPacked]]
- [[potentialSlow]]


Base operators:
- polygon
- union_polygon
- partitioned_union_polygon
- split_polygon
- split_union_polygon
- split_partitioned_union_polygon

suffixes: 2x
''
_filtered
_inflated
_deflated
_i4HV
_i4D
_i8D
_i16D
_iXHV
_iXD
_d4HV
_d4D
_d8D
_d16D
_dXHV
_dXD

polygon_iXd(polygon_data_item, inflatesize)
polygon_iXhv(polygon_data_item, inflatesize)

These functions result in inflated versions of an original polygon_data_item.
There are different ways of inflating polygons related to how angles are treated.
Multiple functions are implemented, the figure shows 4 of these functions. See the differences in how the angles are rounded off.
X represents a user defined degree of roundness, which can be 4, 8 or 16.
The suffix 'd' or 'hv' is used for the kernel; diagonal (diamond shaped) or horizontal-vertical (square shaped).
For these inflations the [Minkowski sum method](https://www.boost.org/doc/libs/1_51_0/libs/polygon/doc/gtl_minkowski_tutorial.htm) is used.
The inflatesize [parameter](https://github.com/ObjectVision/GeoDMS/wiki/Parameter) indicates with how many units in the coordinate system used the original polygon is inflated.
