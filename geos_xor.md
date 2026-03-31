*[Geometric functions](Geometric-functions) > geos_xor*

## syntax

* geos_xor(*polygon_data_item1*, *polygon_data_item2*)

## description

geos_xor(*polygon_data_item1*, *polygon_data_item2*) results in a data item with the symmetric difference of the two polygon arguments. The result contains, for each element, the area covered by exactly one of the two polygon arguments (i.e., the union minus the intersection).

The operator is applied element-by-element. Both domains need to match, or one of the arguments needs to be a [parameter](Parameter) (void domain).

The *geos_* prefix of the function name indicates that the implementation of the operator uses [geos](geos).

This operator is also automatically invoked by the `^` operator when used with [fpoint](Fpoint) or [dpoint](Dpoint) polygon data items.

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
attribute<fpoint> geometry_xor (district) := geos_xor(geometry_A, geometry_B);
// equivalent to:
attribute<fpoint> geometry_xor (district) := geometry_A ^ geometry_B;
```

## see also

* [geos_intersect](geos_intersect)
* [geos_union](geos_union)
* [geos_difference](geos_difference)
* [bg_xor](bg_xor)

*GeoDMS ©[Object Vision BV](https://objectvision.nl/). Source code distributed under [GNU GPL-3](https://github.com/ObjectVision/GeoDMS/blob/v14/license.txt). Documentation distributed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.en).*
