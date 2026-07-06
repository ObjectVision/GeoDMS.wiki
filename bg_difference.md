*[[Geometric functions]] bg_difference*

![](images/Polygon_difference_w440.png)

## syntax
- bg_difference(*polygon_data_itemA*, *polygon_data_itemB*)

## definition

bg_difference(*polygon_data_itemA*, *polygon_data_itemB*) or *polygon_data_itemA* - *polygon_data_itemB* results in a new [[polygon]] [[data item]] with the element by element **difference** of the two [[arguments|argument]]: *polygon_data_itemA* and *polygon_data_itemB*.

The left part of the figure illustrates the arguments: *polygon_data_itemA* and *polygon_data_itemB*.

The resulting polygon (right side of the image) is the difference between the original square (*polygon_data_itemA*) and the district *polygon_data_itemB*.

## description


## applies to

data items *polygon_data_itemA* and *polygon_data_itemB* 

## conditions

1. The [[composition type|composition]] of the arguments items needs to be polygon.
2. The domain of the arguments must match or be [[void]].

## since version

7.112

## example
```
parameter<ipoint> geometry (poly) := bg_difference(square/geometry[0], union_polygon/geometry);
```

## see also
- [[sub (difference)]]
