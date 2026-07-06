*[[Geometric functions]] arc2segm(ent)*

## syntax

- arc2segm(*arc_polygon_dataitem*)

## definition

arc2segm(*arc_polygon_dataitem*) **divides** an [[arc]] or [[polygon]] [[data item]] *arc_polygon_dataitem* **into [[segments|segment]]**.

The function results in a new [[domain unit]] with three [[subitems|subitem]]:

1. point: a [[point]] data item with the first point of each segment;
2. nextpoint: a point data item with the last point of each segment.
3. sequence_rel: relation to the *arc_polygon_dataitem*

## description

The arc2segm function is used to split an arc geometry into intermediates that become nodes in a network. This operator can also be applied to polygons; however, when the set includes lakes, it generates "lines" for the connecting lines. 

## applies to

data item *arc_polygon_dataitem* with fpoint or dpoint [[value type]] and [[composition type|composition]] arc or polygon.

## performance

O(n) where n = total number of points across all arcs/polygons. Single pass creating one segment for each pair of consecutive points.

## example

```
unit<uint32> segments := arc2segm(road/geometry);
```

| road/geometry                                         |
|-------------------------------------------------------|
| {2 {399246, 112631}{398599, 111866}}                  |
| {3 {398599, 111866}{399495, 111924} {401801, 111524}} |
| {2 {401529, 114921}{398584, 114823}}                  |

*domain Road, nr of rows = 3*

| **point**            | **nextpoint**        | **sequence_rel** |
|----------------------|----------------------|----------------------|
| **{399246, 112631}** | **{398599, 111866}** | *0* | 
| **{398599, 111866}** | **{399495, 111924}** | *1* |
| **{399495, 111924}** | **{401801, 111524}** | *1* |
| **{401529, 114921}** | **{398584, 114823}** | *2* |

*domain segments, nr of rows = 4*