*[Geometric functions](Geometric-functions) > geos_polygon*

## syntax

* geos_polygon(*polygon_data_item*)

## description

geos_polygon(*polygon_data_item*) results in a data item with the same domain as the *polygon_data_item*, with the geometry cleaned and validated using the [geos](geos) library. It can be used to repair or normalize polygon geometries.

The *geos_* prefix of the function name indicates that the implementation of the operator uses [geos](geos).

Only [dpoint](Dpoint) (double precision) coordinates are fully supported for GEOS-based polygon operations. For [fpoint](Fpoint) coordinates a deprecation warning is issued; use [bg_polygon](bg_polygon) or convert to dpoint.

## applies to

* [attribute](Attribute) *polygon_data_item* with a polygon [value type](Value-type)

## conditions

1. The [composition type](Composition) of the *polygon_data_item* needs to be polygon.
2. The order of points in the *polygon_data_item* needs to be clockwise for exterior bounds and counterclockwise for holes (right-hand-rule).

## since version

14.0

## example

```
attribute<dpoint> geometry_clean (district) := geos_polygon(district/geometry);
```

## see also

* [geos_union_polygon](geos_union_polygon)
* [geos_split_polygon](geos_split_polygon)
* [bg_polygon](bg_polygon)

*GeoDMS ©[Object Vision BV](https://objectvision.nl/). Source code distributed under [GNU GPL-3](https://github.com/ObjectVision/GeoDMS/blob/v14/license.txt). Documentation distributed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.en).*
