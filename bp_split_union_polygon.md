*[[Geometric functions]] bp_split_union_polygon*

## syntax

- bp_split_union_polygon(*polygon_data_item*)
- bp_split_union_polygon(*polygon_data_item*, *relation*) (formerly known as [[split_partitioned_union_polygon]])

## description

bp_split_union_polygon(polygon_data_item, relation) results in a new uint32 [[domain unit]] with **single polygons** for each (multi)[[polygon]] in the *polygon_data_item* [[argument]], and also dissolves over the relation.

## applies to

attribute *polygon_data_item* with an ipoint or spoint [[value type]]

## conditions

1. The [[composition type|composition]] of the *polygon_data_item* argument needs to be polygon.
2. The domain unit of the *polygon_data_item* [[argument]] must be of value type uint32.

## since version
15.6.0

## example

```
unit<uint32> split_dissolve := bp_split_union_polygon(multipolygon/geometry, id(multipolygon));
```

```
unit<uint32> split_dissolve := bp_split_union_polygon(multipolygon/geometry);
```

## see also
- [[union_polygon (dissolve)]]
- [[bp_union_polygon]]
- [[bp_split_polygon]]