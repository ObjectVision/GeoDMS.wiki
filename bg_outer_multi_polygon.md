*[[Geometric functions]] bg_outer_multi_polygon*

[[images/Bg_outer_multi_polygon.png]]

## syntax
- bg_outer_multi_polygon(*polygon_data_item*, *size*, *nr_angles*)

## definition

bg_outer_multi_polygon(*polygon_data_item*) results in a [[polygon]] [[data item]] with the <B>outer ring of each polygon</B> in the *polygon_data_item*. The resulting data item has the same [[domain unit]] as the *polygon_data_item*.


The *bg_* prefix of the function name indicates that the implementation of operator uses [boost geometry](https://www.boost.org/doc/libs/1_80_0/libs/geometry/doc/html/index.html) library.

A variant _bg_outer_single_polygon_ with the same signature can be used to buffer single polygons.

## description

The bg_outer_multi_polygon function can be used to get the outer boundary of a polygon. It removes all interior lakes, islands in these lakes etc. 


## applies to

- [[attribute]] *polygon_data_item* with a point [[value type]] and a [[composition type|composition]] polygon.

## since version

14.11.2

## example
```
attribute<fpoint> outer_polygon (polygon, district) := bg_outer_multi_polygon(polyset/geometry);
```
