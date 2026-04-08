*[Geometric functions](Geometric-functions) > cgal_overlay_polygon*

## syntax

* cgal_overlay_polygon(*polygon_data_item*)
* cgal_overlay_polygon(*polygon_data_item1*, *polygon_data_item2*)

## description

cgal_overlay_polygon computes the spatial overlay between polygon sets, resulting in a new domain containing all intersecting polygon pairs with their combined geometry.

With one argument, cgal_overlay_polygon(*polygon_data_item*) computes a self-overlay: all pairs of polygons within the dataset that spatially overlap are found and their intersection geometries are computed.

With two arguments, cgal_overlay_polygon(*polygon_data_item1*, *polygon_data_item2*) computes an overlay between two polygon datasets. All pairs of polygons from the two datasets that spatially overlap are found and their intersection geometries are computed.

The *cgal_* prefix of the function name indicates that the implementation of the operator uses [CGAL](cgal), which provides exact predicates and exact constructions for maximum numerical precision.

## applies to

* [attribute](Attribute) *polygon_data_item1* with a polygon [value type](Value-type)
* [attribute](Attribute) *polygon_data_item2* (optional) with a polygon [value type](Value-type), compatible with *polygon_data_item1*

## conditions

1. The [composition type](Composition) of the arguments needs to be polygon.
2. The value types of both arguments must be compatible (same point type).

## result

The result is a container (new domain unit of type uint32) with:
* `geometry`: the intersection polygon geometry for each overlapping pair
* `first_rel`: relation to the domain of *polygon_data_item1* (absent if domain is void)
* `second_rel`: relation to the domain of *polygon_data_item2* (absent if domain is void, or in 1-argument form)

## since version

14.0

## example

```
unit<uint32> overlay := cgal_overlay_polygon(land_use/geometry, district/geometry)
{
    attribute<dpoint>    geometry;
    attribute<land_use>  first_rel;
    attribute<district>  second_rel;
}
```

## see also

* [cgal_intersect](cgal_intersect)
* [cgal_polygon_connectivity](cgal_polygon_connectivity)
* [geos_overlay_polygon](geos_overlay_polygon)
* [bg_overlay_polygon](bg_overlay_polygon)
* [bp_overlay_polygon](bp_overlay_polygon)

