*[[Geometric functions]] split_partitioned_union_polygon*

The name split_partitioned_union_polygon is not an operator: an expression that uses it fails with an unknown-operator error. Dissolving per group and then splitting is [[bp_split_union_polygon]](*polygon_data_item*, *relation*) in the [[boost polygon]] implementation, so writing `bp_split_union_polygon` for `split_partitioned_union_polygon` repairs such an expression. For double precision coordinates, use [[geos_split_union_polygon]]; see [[polygon operators]] for the other implementations.

## syntax

- split_partitioned_union_polygon(*polygon_data_item*, *relation*)

## description

split_partitioned_union_polygon(polygon_data_item, relation) results in a new uint32 [[domain unit]] with **single polygons** for each (multi)[[polygon]] in the *polygon_data_item* [[argument]], and also dissolves over the relation.

## applies to

attribute *polygon_data_item* with an ipoint or spoint [[value type]]

## conditions

1. The [[composition type|composition]] of the *polygon_data_item* argument needs to be polygon.
2. The domain unit of the *polygon_data_item* [[argument]] must be of value type uint32.

## since version

7.042; removed in 20.7.0

## example

```
unit<uint32> split_dissolve := bp_split_union_polygon(multipolygon/geometry, id(multipolygon));
```

## see also
- [[union_polygon (dissolve)]]