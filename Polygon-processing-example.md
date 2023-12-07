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