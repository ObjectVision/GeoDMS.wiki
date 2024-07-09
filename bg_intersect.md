[[images/Polygon_multiply_w440.png]]

## syntax
* bg_intersect(polygon_data_itemA, polygon_data_itemB)



## description
bg_intersect(polygon_data_itemA, polygon_data_itemB) results in a new multi [polygon](https://github.com/ObjectVision/GeoDMS/wiki/Polygon) [data item](https://github.com/ObjectVision/GeoDMS/wiki/Data-item) with the element by element intersection of the two polygon_data_itemA and polygon_data_itemB data items.

## applies to
data items polygon_data_itemA and polygon_data_itemB.

## conditions
The [composition type](https://github.com/ObjectVision/GeoDMS/wiki/Composition) of the [arguments](https://github.com/ObjectVision/GeoDMS/wiki/Argument) needs to be polygon. The [domain unit](https://github.com/ObjectVision/GeoDMS/wiki/Domain-unit) of the arguments must match of be [void](https://github.com/ObjectVision/GeoDMS/wiki/Void).

## since version
15.4.0

## example
```
parameter<fpoint> Intersected (poly) := bg_intersect(polygon_data_itemA, polygon_data_itemB);
```

## see also
[union_polygon (dissolve)](https://github.com/ObjectVision/GeoDMS/wiki/Union_polygon-%28dissolve%29)
[add](https://github.com/ObjectVision/GeoDMS/wiki/Add)