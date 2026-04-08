*[Geometric functions](Geometric-functions) > cgal_xor*

## syntax

* cgal_xor(*polygon_data_item1*, *polygon_data_item2*)

## description

cgal_xor(*polygon_data_item1*, *polygon_data_item2*) results in a data item with the symmetric difference of the two polygon arguments. The result contains, for each element, the area covered by exactly one of the two polygon arguments (i.e., the union minus the intersection).

The operator is applied element-by-element. Both domains need to match, or one of the arguments needs to be a [parameter](Parameter) (void domain).

The *cgal_* prefix of the function name indicates that the implementation of the operator uses [CGAL](cgal), which provides exact predicates and exact constructions for maximum numerical precision.

## applies to

* [attribute](Attribute) *polygon_data_item1* with a polygon [value type](Value-type)
* [attribute](Attribute) *polygon_data_item2* with a polygon [value type](Value-type)

The value types of both arguments must be compatible (same point type).

## conditions

1. The [composition type](Composition) of both arguments needs to be polygon.
2. The domains of the two arguments must match, or one argument must have a void domain (parameter).

## since version

14.0

## example

```
attribute<dpoint> geometry_xor (district) := cgal_xor(geometry_A, geometry_B);
```

## see also

* [cgal_intersect](cgal_intersect)
* [cgal_union](cgal_union)
* [cgal_difference](cgal_difference)
* [geos_xor](geos_xor)
* [bg_xor](bg_xor)

