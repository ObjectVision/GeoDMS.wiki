*[[Geometric functions]] partitioned_union_polygon (dissolve by attribute)*

The name partitioned_union_polygon is not an operator: an expression that uses it fails with an unknown-operator error. The dissolve by attribute is the dissolve with the relation as second argument: [[bp_union_polygon]](*polygon_data_item*, *relation*) in the [[boost polygon]] implementation, so writing `bp_union_polygon` for `partitioned_union_polygon` repairs such an expression. The other implementations are [[geos_union_polygon]], [[bg_union_polygon]], [[cgal_union_polygon]] and [[dms_union_polygon]]; see [[polygon operators]] for the choice between them.

![](images/Union_polygon_part_w320.png)

## syntax

- partitioned_union_polygon(*polygon_data_item*, *relation*)

## description

partitioned_union_polygon(*polygon_data_item*, *relation*) results in an attribute with all polygons from *polygon_data_item*, grouped by the [[argument]] *[[relation]]*.

Lines between adjacent polygons within each group are removed.

The [[domain unit]] of the resulting [[attribute]] is the [[values unit]] of the *relation*.

In other GIS software the term **dissolve** is often used for this operation.

## applies to

- attribute *polygon_data_item* with an ipoint or spoint [[value type]]
- *relation* with a value type of the group CanBeDomainUnit

## conditions

1.  The [[composition type|composition]] of the *polygon_data_item* item needs to be polygon.
2.  The domain unit of the *polygon_data_item* item must be of value type uint32.
3.  The domain unit of arguments *polygon_data_item* and *relation* must match.
4.  The order of points in the *polygon_data_item* needs to be clockwise for exterior bounds and counter clockwise for holes in polygons (right-hand-rule).

This function results in problems for (integer) coordinates larger than 2^25 (after translation where the first point is moved to (0, 0)). If your integer coordinates for instance represent mm, 2^25[mm] = about 33[km]. The reason is that for calculating intersections, products of coordinates are calculated and casted to float64 with a 53 bits mantissa (in the development/test environment of boost::polygon these were float80 values with a 64 bits mantissa). We advise to keep the size of your integer coordinates for polygons limited and for instance do not use a mm precision for country borders (meter or kilometer might be sufficient).

## since version

7.042; removed in 20.7.0

## performance

O(n * m * log m) where n = number of polygons and m = average vertices per polygon, similar to [[union_polygon (dissolve)]]. Operations are performed per partition, so smaller partitions improve performance.

## example

```
attribute<ipoint> geometry (polygon, region) := 
   bp_union_polygon(ipolygon(district/geometry), region_rel);
```

## see also

- [[union_polygon (dissolve)]]