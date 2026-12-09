*[Geometric functions](Geometric-functions) > geos_polygon*

## syntax

* geos_polygon(*polygon_data_item*)

## description

geos_polygon(*polygon_data_item*) results in a data item with the same domain as the *polygon_data_item*, with the geometry read and written back by the [geos](https://libgeos.org/) library. It can be used to repair or normalize polygon geometries: each element comes back with its outer rings wound clockwise and its holes counterclockwise, and an element that is not valid is repaired, with its outer rings as shells and its holes subtracted; see [invalid polygons](Geos#invalid-polygons).

The *geos_* prefix of the function name indicates that the implementation of the operator uses [geos](https://libgeos.org/).

Only [dpoint](Dpoint) (double precision) coordinates are supported for GEOS-based polygon operations. For [fpoint](Fpoint) coordinates the operator fails with *Cannot find operator for these arguments*. Convert the geometry to dpoint first, for example `geos_polygon(geometry[rdc_dpoint])` with a dpoint unit `rdc_dpoint` in the same coordinate system.

## applies to

* [attribute](Attribute) *polygon_data_item* with a polygon [value type](Value-type)

## conditions

1. The [composition type](Composition) of the *polygon_data_item* needs to be polygon.
2. The order of points in the *polygon_data_item* needs to be clockwise for exterior bounds and counterclockwise for holes (right-hand-rule). A feature whose rings are *all* reversed is read correctly anyway and comes back correctly wound. A feature that is only *partly* flipped still needs [fix_winding_order](fix_winding_order). See [Point order in polygons](Point-order-in-polygons#what-the-readers-accept).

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


