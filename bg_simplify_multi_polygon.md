*[[Geometric functions]] bg_simplify_multi_polygon*

![](images/Bg_simplify_polygon_w320.png)

## syntax
- bg_simplify_multi_polygon(*multi_polygon_data_item*, *simplifyfactor*)

## description

bg_simplify_multi_polygon(*multi_polygon_data_item, simplifyfactor*) results in a [[data item]] with the geometry of the *multi_polygon_data_item*, in which the geometric structure is simplified. Near points are combined to a single point. What is near is configured with the *simplifyfactor*, a [[parameter]] indicating for which distance points are combined. No metric needs to be configured for the *simplifyfactor,* it is using the [[metric]] of the [[coordinate system]].

The *bg_* prefix of the function name indicates that the implementation of the operator uses the [boost geometry](https://www.boost.org/doc/libs/1_80_0/libs/geometry/doc/html/index.html) library, more specifically, the
[simplify](https://www.boost.org/doc/libs/1_80_0/libs/geometry/doc/html/geometry/reference/algorithms/simplify/simplify_3.html) function.

[[bg_simplify_polygon]], with the same signature, simplifies the rings of single polygons one by one.

## applies to

- [[attribute]] *multi_polygon_data_item* with a point [[value type]] 
- parameter simplifyfactor with a [[float64]] value type

*simplifyfactor* must be a parameter with a defined value of 0 or more. An attribute is refused with *the tolerance must be a parameter*, and a negative or null value with *the tolerance must be a defined value of 0 or more*.

## conditions

1. The [[composition type|composition]] type of the *multi_polygon_data_item* item needs to be polygon.
2. The order of points in the *multi_polygon_data_item* needs to be clockwise for exterior bounds and counter clockwise for holes in polygons (right-hand-rule).

This function may result in losing the adjacency of polygons and in overlapping polygons, as shown in the figure above. We advise to be careful with functions like [[point_in_polygon]] on the resulting geometries. If you want to simplify your polygons while maintaining the topology, use the [[Poly to grid to (simplified) polygon]] script.

## since version

7.409

## performance

O(n * k) where n = number of polygons and k = average vertices per polygon. Uses Douglas-Peucker algorithm. Output size depends on *simplifyfactor* relative to geometry detail.

## example
```
attribute<fpoint> geometry_simplified (polygon, city) := bg_simplify_multi_polygon(city/geometry, 10.0);
```

## see also
- [[bg_simplify_polygon]]
- [[bg_simplify_linestring]]
- [[Poly to grid to (simplified) polygon]]