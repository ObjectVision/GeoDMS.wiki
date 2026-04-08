*[Geometric functions](Geometric-functions) > bp_intersect*

## syntax

* bp_intersect(*polygon_data_item1*, *polygon_data_item2*)

## description

bp_intersect(*polygon_data_item1*, *polygon_data_item2*) results in a data item with the intersection of the two polygon arguments. The result contains, for each element, the area that both polygon arguments have in common.

The operator is applied element-by-element. Both domains need to match, or one of the arguments needs to be a [parameter](Parameter) (void domain).

The *bp_* prefix of the function name indicates that the implementation of the operator uses the [Boost Polygon](boost-polygon) library, which requires integer coordinates.

This operator is also automatically invoked by the `*` and `&` operators when used with [ipoint](Ipoint) or [spoint](Spoint) polygon data items.

## applies to

* [attribute](Attribute) *polygon_data_item1* with a polygon [value type](Value-type) with integer coordinates ([ipoint](Ipoint) or [spoint](Spoint))
* [attribute](Attribute) *polygon_data_item2* with a polygon [value type](Value-type) with integer coordinates ([ipoint](Ipoint) or [spoint](Spoint))

The value types of both arguments must be compatible (same point type).

## conditions

1. The [composition type](Composition) of both arguments needs to be polygon.
2. The domains of the two arguments must match, or one argument must have a void domain (parameter).
3. The polygon data items must have integer coordinates (ipoint or spoint).

This function results in problems for (integer) coordinates larger than 2^25 (after translation where the first point is moved to (0, 0)). If your integer coordinates, for instance, represent mm, 2^25[mm] = about 33 [km]. We advise you to keep the size of your integer coordinates for polygons limited.

## since version

15.6.0

## example

```
attribute<ipoint> geometry_intersection (district) := bp_intersect(district/geometry, municipality/geometry);
// equivalent to (for integer coordinates):
attribute<ipoint> geometry_intersection (district) := district/geometry * municipality/geometry;
```

## see also

* [bp_union](bp_union)
* [bp_difference](bp_difference)
* [bp_xor](bp_xor)
* [geos_intersect](geos_intersect)
* [cgal_intersect](cgal_intersect)
* [Mul (polygon intersection)](Mul-(polygon-intersection))

