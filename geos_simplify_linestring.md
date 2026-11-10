*[[Geometric functions]] geos_simplify_linestring*

## syntax

- geos_simplify_linestring(*arc_data_item*, *simplifyfactor*)

## description

geos_simplify_linestring(*arc_data_item, simplifyfactor*) results in a data item with the geometry of the *arc_data_item*, in which the geometric structure is simplified. Near points are combined into a single point. What is near is configured with the *simplifyfactor*, a [[parameter]] indicating for which distance points are combined. No metric needs to be configured for the *simplifyfactor*, it uses the [[metric]] of the [[coordinate system]].

An arc without points, as a null shape record or a selection easily gives, results in an empty arc.

The *geos_* prefix of the function name indicates that the implementation of the operator uses [geos](https://libgeos.org/).

## applies to

- [[attribute]] *arc_data_item* with a point [[value type]]
- [[parameter]] *simplifyfactor* with a [[float64]] value type

*simplifyfactor* must be a parameter with a defined value of 0 or more. An attribute is refused with *the tolerance must be a parameter*, and a negative or null value with *the tolerance must be a defined value of 0 or more*.

## conditions

1. The [[composition type|composition]] of the *arc_data_item* needs to be arc.
2. The order of points in the *arc_data_item* needs to be clockwise for exterior bounds and counterclockwise for holes in polygons (right-hand-rule).

## since version



## example
```
attribute<fpoint> geometry_simplified (arc, road) := geos_simplify_linestring(road/geometry, 10.0);
```

## see also

- [[bg_simplify_polygon]]
- [[bg_simplify_multi_polygon]]