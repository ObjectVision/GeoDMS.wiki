*[[Geometric functions]] bg_intersect*

[[images/Polygon_multiply_w440.png]]

## syntax
* bg_intersect(polygon_data_itemA, polygon_data_itemB)

## description
bg_intersect(polygon_data_itemA, polygon_data_itemB) results in a new multi [[polygon]] [[data item]] with the element by element intersection of the two polygon_data_itemA and polygon_data_itemB data items.

## applies to
data items polygon_data_itemA and polygon_data_itemB.

## conditions
The [[composition | composition type]] of the [[arguments|argument]] needs to be polygon. The [[domain unit]] of the arguments must match of be [[void]].

## since version
15.4.0

## example
```
parameter<fpoint> Intersected (poly) := bg_intersect(polygon_data_itemA, polygon_data_itemB);
```

## see also
* [mul_polygon](Mul-%28polygon-intersection%29)
