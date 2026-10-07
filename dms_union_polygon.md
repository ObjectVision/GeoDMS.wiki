*[[Geometric functions]] dms_union_polygon*

## syntax

* dms_union_polygon(*polygon_data_item*)
* dms_union_polygon(*polygon_data_item*, *partition_attribute*)

## description

dms_union_polygon(*polygon_data_item*) dissolves every polygon of the argument into one value: the union of them all, as a [[parameter]] with a [[void]] domain.

dms_union_polygon(*polygon_data_item*, *partition_attribute*) dissolves per group. Polygons that share a partition value are merged, and the result has one element per value of the partition attribute's [[values unit]]. This is the dissolve by attribute of GIS terminology.

Unlike the four library variants, **the elements do not have to be valid polygons**: each is read under the even-odd rule of the [[dms polygon operators]] family, so a source with self-intersecting rings, flipped holes or unclosed rings dissolves without a repair pass. A dissolve of an invalid element with a valid one is well defined, which is what the family exists for.

Every element is cleaned alone, and the cleaned rings are then noded together once, on one grid for the whole call: for float coordinates the grid is derived from the declared range of the [[values unit]] when it has one, and from the extent of all the elements otherwise, so the answer depends neither on the order of the elements nor on how the attribute is tiled. A face is inside the result when the number of elements covering it is not zero, so an element wound the wrong way round still adds to the union rather than cutting a hole. The work grows with the number of vertices and crossings rather than with the square of the number of elements.

## applies to

* [[attribute]] *polygon_data_item* with a polygon [[value type]]: spoint, ipoint, wpoint, upoint, fpoint or dpoint
* [[attribute]] *partition_attribute* (optional) with a [[categorical]] value type, over the same [[domain unit]] as *polygon_data_item*

## conditions

1. The [[composition type|composition]] of the *polygon_data_item* needs to be polygon.
2. A *partition_attribute*, when given, must have the same domain as *polygon_data_item*.

**Since GeoDMS 20.23.1** a dissolve of nothing returns nothing. Before, on a [[values unit]] that declares no range (plain dpoint, for instance), dms_union_polygon stopped with *no lattice can be derived for this dissolve* when the *polygon_data_item* had no elements or only empty polygons, such as the dissolve of an empty intersection, and also when any polygon held one null point.

## since version

20.20.0

## example

```
parameter<ipoint>  country  (polygon) := dms_union_polygon(municipality/geometry);
attribute<ipoint>  province (province, polygon) := dms_union_polygon(municipality/geometry, municipality/province_rel);
```

## see also

* [[dms polygon operators]] - *the family: the even-odd rule, the grid and what the result looks like*
* [[dms_polygon]] - *the same reading, per element, without dissolving*
* [[dms_split_union_polygon]] - *the dissolve, then split into single polygons*
* [[geos_union_polygon]], [[bp_union_polygon]], [[bg_union_polygon]], [[cgal_union_polygon]] - *the same operator on the geometry libraries*
* [[Dissolve (merge geometries)]] - *the configuration example*
* [[Cleaning invalid polygons]] - *the worked example of the family*
