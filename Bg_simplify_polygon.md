---
title: Bg simplify polygon
permalink: /Bg_simplify_polygon/
---

*[Geometric functions](/Geometric_functions "wikilink")
bg_simplify_polygon*

[left](/File:bg_simplify_polygon_w320.png "wikilink")

## syntax

-   bg_simplify_polygon(*polygon_data_item*, *simplifyfactor*)

## description

bg_simplify_polygon(*polygon_data_item, simplifyfactor*) results in a
[data item](/data_item "wikilink") with the geometry of the
*polygon_data_item*, in which the geometric structure is simplified.
Near points are combined to a single point. What is near is configured
with the *simplifyfactor*, a [parameter](/parameter "wikilink")
indicating for which distance points are combined. No metric needs to be
configured for the *simplifyfactor,* it is using the
[metric](/metric "wikilink") of the [coordinate
system](/coordinate_system "wikilink").

The *bg_* prefix of the function name indicates that the implementation
of operator uses [boost
geometry](https://www.boost.org/doc/libs/1_80_0/libs/geometry/doc/html/index.html)
library, more specifically, the
[simplify](https://www.boost.org/doc/libs/1_80_0/libs/geometry/doc/html/geometry/reference/algorithms/simplify/simplify_3.html)
function.

## applies to

-   [attribute](/attribute "wikilink") *polygon_data_item* with an point
    [value type](/value_type "wikilink")
-   [parameter](/parameter "wikilink") simplifyfactor with a
    [float64](/float64 "wikilink") [value type](/value_type "wikilink")

## conditions

1.  The [composition](/composition "wikilink") type of the
    *polygon_data_item* item needs to be polygon.
2.  The order of points in the *polygon_data_item* needs to be clockwise
    for exterior bounds and counter clockwise for holes in polygons
    (right-hand-rule).

This function may result in losing the adjacency of polygons and in
overlapping polygons, as shown in the figure above. We advice to be
careful with functions like
[point_in_polygon](/point_in_polygon "wikilink") on the resulting
geometries.

## since version

7.409

## example

[`attribute`](/attribute "wikilink")<fpoint>` geometry_simplified (polygon, district) := `**`bg_simplify_polygon`**`(District/geometry, 10.0);`