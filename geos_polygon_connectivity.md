*[Geometric functions](Geometric-functions) > geos_polygon_connectivity*

## syntax

* geos_polygon_connectivity(*polygon_data_item*)

## description

geos_polygon_connectivity(*polygon_data_item*) finds all pairs of adjacent (touching or overlapping) polygons in the *polygon_data_item* and returns them as a new domain.

The result is a new domain unit (uint32) where each entry represents one adjacency relationship between two polygons. Two sub-attributes relate each entry back to the first and second polygon in the pair.

The *geos_* prefix of the function name indicates that the implementation of the operator uses [geos](geos).

## applies to

* [attribute](Attribute) *polygon_data_item* with a polygon [value type](Value-type)

## conditions

1. The [composition type](Composition) of the *polygon_data_item* needs to be polygon.

## result

The result is a container (new domain unit of type uint32) with:
* `F1`: relation to the domain of *polygon_data_item* for the first polygon in each adjacent pair
* `F2`: relation to the domain of *polygon_data_item* for the second polygon in each adjacent pair

## since version

14.0

## example

```
unit<uint32> adjacency := geos_polygon_connectivity(district/geometry)
{
    attribute<district> F1;
    attribute<district> F2;
}
```

## see also

* [geos_overlay_polygon](geos_overlay_polygon)
* [bg_polygon_connectivity](bg_polygon_connectivity)
* [bp_polygon_connectivity](bp_polygon_connectivity)
* [box_connectivity](box_connectivity)

*GeoDMS ©[Object Vision BV](https://objectvision.nl/). Source code distributed under [GNU GPL-3](https://github.com/ObjectVision/GeoDMS/blob/v14/license.txt). Documentation distributed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.en).*
