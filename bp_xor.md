*[Geometric functions](Geometric-functions) > bp_xor*

## syntax

* bp_xor(*polygon_data_item1*, *polygon_data_item2*)

## description

bp_xor(*polygon_data_item1*, *polygon_data_item2*) results in a data item with the symmetric difference of the two polygon arguments. The result contains, for each element, the area covered by exactly one of the two polygon arguments (i.e., the union minus the intersection).

The operator is applied element-by-element. Both domains need to match, or one of the arguments needs to be a [parameter](Parameter) (void domain).

The *bp_* prefix of the function name indicates that the implementation of the operator uses the [Boost Polygon](boost-polygon) library, which requires integer coordinates.

The `^` operator and the function bitxor apply this operator to [ipoint](Ipoint) and [spoint](Spoint) polygon data items; on fpoint and dpoint polygons they apply [[geos_xor]].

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

15.6.0; the function bitxor on spoint and ipoint polygons since 20.29.0

## example

```
attribute<ipoint> geometry_xor (district) := bp_xor(geometry_A, geometry_B);
// equivalent to (for integer coordinates):
attribute<ipoint> geometry_xor (district) := geometry_A ^ geometry_B;
```

## see also

* [bp_intersect](bp_intersect)
* [bp_union](bp_union)
* [bp_difference](bp_difference)
* [geos_xor](geos_xor)
* [cgal_xor](cgal_xor)

