*[Geometric functions](Geometric-functions) > geos_difference*

## syntax

* geos_difference(*polygon_data_item1*, *polygon_data_item2*)

## description

geos_difference(*polygon_data_item1*, *polygon_data_item2*) results in a data item with the difference of the two polygon arguments. The result contains, for each element, the area of the first argument that is not covered by the second argument (A minus B).

The operator is applied element-by-element. Both domains need to match, or one of the arguments needs to be a [parameter](Parameter) (void domain).

The *geos_* prefix of the function name indicates that the implementation of the operator uses [geos](https://libgeos.org/).

An operand that is not a valid polygon is repaired first, with its outer rings as shells and its holes subtracted; see [invalid polygons](Geos#invalid-polygons).

This operator is also automatically invoked by the `-` operator when used with [fpoint](Fpoint) or [dpoint](Dpoint) polygon data items.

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
attribute<fpoint> geometry_difference (district) := geos_difference(district/geometry, water/geometry);
// equivalent to:
attribute<fpoint> geometry_difference (district) := district/geometry - water/geometry;
```

## see also

* [geos_intersect](geos_intersect)
* [geos_union](geos_union)
* [geos_xor](geos_xor)
* [bg_difference](bg_difference)
* [[dms_difference]] - *GeoDMS's own implementation, for input that is not valid, with an optional grid size as tolerance*
* [[Sub (difference)|Sub-(difference)]]


