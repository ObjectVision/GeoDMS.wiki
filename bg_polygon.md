*[Geometric functions](Geometric-functions) > bg_polygon*

## syntax

* bg_polygon(*polygon_data_item*)

## description

bg_polygon(*polygon_data_item*) results in a data item with the same domain as the *polygon_data_item*, with the geometry cleaned and validated using the [boost geometry](https://www.boost.org/doc/libs/1_80_0/libs/geometry/doc/html/index.html) library. It can be used to repair or normalize polygon geometries (e.g. fix ring orientation and remove self-intersections).

The *bg_* prefix of the function name indicates that the implementation of the operator uses [boost geometry](https://www.boost.org/doc/libs/1_80_0/libs/geometry/doc/html/index.html). Unlike [geos_polygon](geos_polygon) it also supports [fpoint](Fpoint) (single precision) coordinates.

## applies to

* [attribute](Attribute) *polygon_data_item* with a polygon [value type](Value-type)

## conditions

1. The [composition type](Composition) of the *polygon_data_item* needs to be polygon.

## since version

15.6.0

## example

```
attribute<fpoint> geometry_clean (district) := bg_polygon(district/geometry);
```

## see also

* [bg_union_polygon](bg_union_polygon)
* [bg_split_polygon](bg_split_polygon)
* [geos_polygon](geos_polygon)
* [cgal_polygon](cgal_polygon)
* [bp_polygon](bp_polygon)
