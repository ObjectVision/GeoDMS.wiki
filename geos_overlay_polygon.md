*[Geometric functions](Geometric-functions) > geos_overlay_polygon*

## syntax

* geos_overlay_polygon(*polygon_data_item*)
* geos_overlay_polygon(*polygon_data_item1*, *polygon_data_item2*)

## description

geos_overlay_polygon computes the spatial overlay between polygon sets, resulting in a new domain containing all intersecting polygon pairs with their combined geometry.

With one argument, geos_overlay_polygon(*polygon_data_item*) computes a self-overlay: all pairs of polygons within the dataset that spatially overlap or touch are found and their intersection geometries are computed. Each pair occurs once, with first_rel < second_rel, and a polygon is never paired with itself.

With two arguments, geos_overlay_polygon(*polygon_data_item1*, *polygon_data_item2*) computes an overlay between two polygon datasets. All pairs of polygons from the two datasets that spatially overlap or touch are found and their intersection geometries are computed.

Two polygons form a pair when their intersection is not empty: polygons with a common interior point, and also polygons that only touch, along a shared edge or at a single point. A touching pair has an empty geometry, since a line or a point is not a polygon, so its [[area]] is zero; select on `area(geometry) > 0` to keep the overlapping pairs only, which is what [[bp_overlay_polygon]], [[bg_overlay_polygon]] and [[cgal_overlay_polygon]] find. When only the pairing is needed and not the geometry, [[geos_polygon_connectivity]] finds the same pairs as relations only.

The *geos_* prefix of the function name indicates that the implementation of the operator uses [geos](https://libgeos.org/).

An operand that is not a valid polygon is repaired first, with its outer rings as shells and its holes subtracted; see [invalid polygons](Geos#invalid-polygons).

## applies to

* [attribute](Attribute) *polygon_data_item1* with a polygon [value type](Value-type) with [[dpoint|Dpoint]] coordinates. Other point types are refused with an error; convert with [[dpolygon|Dpolygon]] first.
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

14.0; the one-argument form since 15.7.0

## performance

The work is spread over the threads by the polygons of the first argument, so put the argument with the most, and the smallest, polygons first; see the section on which argument goes first under [[polygon operators]].

## example

```
unit<uint32> overlay := geos_overlay_polygon(land_use/geometry, district/geometry)
{
    attribute<dpoint>    geometry;
    attribute<land_use>  first_rel;
    attribute<district>  second_rel;
}
```

## see also

* [[geos_polygon_connectivity]], the same pairs as relations only, without the intersection geometry
* [[geos_intersect]], the intersection of two polygons element by element, for pairs that are already known
* [[bg_overlay_polygon]], [[cgal_overlay_polygon]] and [[bp_overlay_polygon]], the same operator in the other geometry libraries, which leave the touching pairs out
* [[polygon_connectivity]], the unprefixed pairing within one set of integer coordinates, touching polygons included, with relations F1 and F2
* [[polygon operators]], the comparison of the operators that find pairs of polygons
* [[dms_overlay_polygon]], the same operator in the family that GeoDMS implements itself, which accepts operands that are not valid polygons
* [[Spatial joins and allocation]], the overlay as a spatial inner join

