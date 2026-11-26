*[[Geometric functions]] bg_simplify_linestring*

![](images/Bg_simplify_linestring.png)

## syntax

- bg_simplify_linestring(*arc_data_item*, *simplifyfactor*)

## description

bg_simplify_linestring(*arc_data_item, simplifyfactor*) results in a data item with the geometry of the *arc_data_item*, in which the geometric structure is simplified. Near points are combined to a single point. What is near is configured with the *simplifyfactor*, a [[parameter]] indicating for which distance points are combined. No metric needs to be configured for the *simplifyfactor*, it uses the [[metric]] of the [[coordinate system]].

The *bg_* prefix of the function name indicates that the implementation of the operator uses [boost geometry](https://www.boost.org/doc/libs/1_80_0/libs/geometry/doc/html/index.html)
library, more specifically, the [simplify](https://www.boost.org/doc/libs/1_80_0/libs/geometry/doc/html/geometry/reference/algorithms/simplify/simplify_3.html) function.

## applies to

- [[attribute]] *arc_data_item* with a point [[value type]]
- [[parameter]] *simplifyfactor* with a [[float64]] value type

*simplifyfactor* must be a parameter with a defined value of 0 or more. An attribute is refused with *the tolerance must be a parameter*, and a negative or null value with *the tolerance must be a defined value of 0 or more*.

## conditions

1. The [[composition type|composition]] type of the *arc_data_item* item needs to be arc.
2. The order of points in the *arc_data_item* needs to be clockwise for exterior bounds and counter clockwise for holes in polygons (right-hand-rule).

## since version

8.031

## performance

O(n * k) where n = number of arcs and k = average vertices per arc. Uses Douglas-Peucker algorithm. Output size depends on *simplifyfactor* relative to geometry detail.

## example
```
attribute<fpoint> geometry_simplified (polygon, district) := bg_simplify_linestring(road/geometry, 10.0);
```

## see also

- [[bg_simplify_polygon]]
- [[bg_simplify_multi_polygon]]