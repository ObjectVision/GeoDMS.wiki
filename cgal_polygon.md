*[Geometric functions](Geometric-functions) > cgal_polygon*

## syntax

* cgal_polygon(*polygon_data_item*)

## description

cgal_polygon(*polygon_data_item*) results in a data item with the same domain as the *polygon_data_item*, with the geometry cleaned and validated using the [CGAL](cgal) library. It can be used to repair or normalize polygon geometries.

The *cgal_* prefix of the function name indicates that the implementation of the operator uses [CGAL](cgal), which provides exact predicates and exact constructions for maximum numerical precision. CGAL's polygon repair functionality is particularly robust for handling self-intersecting polygons and other geometric anomalies.

## applies to

* [attribute](Attribute) *polygon_data_item* with a polygon [value type](Value-type)

## conditions

1. The [composition type](Composition) of the *polygon_data_item* needs to be polygon.
2. The order of points in the *polygon_data_item* needs to be clockwise for exterior bounds and counterclockwise for holes (right-hand-rule). **Since GeoDMS 20.19.0** a feature whose rings are *all* flipped is read correctly anyway and comes back correctly wound; before that its outer ring was silently dropped and a lake was promoted to outer ring. A feature that is only *partly* flipped still needs [fix_winding_order](fix_winding_order). See [Point order in polygons](Point-order-in-polygons#what-the-readers-accept).

## since version

14.0

## example

```
attribute<dpoint> geometry_clean (district) := cgal_polygon(district/geometry);
```

## see also

* [cgal_union_polygon](cgal_union_polygon)
* [cgal_split_polygon](cgal_split_polygon)
* [geos_polygon](geos_polygon)
* [bg_polygon](bg_polygon)
* [bp_polygon](bp_polygon)

