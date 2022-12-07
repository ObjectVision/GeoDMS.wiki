---
title: Bg simplify linestring
permalink: /Bg_simplify_linestring/
---

*[Geometric functions](/Geometric_functions "wikilink")
bg_simplify_linestring*

[left](/File:bg_simplify_linestring.png "wikilink")

## syntax

-   bg_simplify_linestring(*arc_data_item*, *simplifyfactor*)

## description

bg_simplify_linestring(*arc_data_item, simplifyfactor*) results in a
[data item](/data_item "wikilink") with the geometry of the
*arc_data_item*, in which the geometric structure is simplified. Near
points are combined to a single point. What is near is configured with
the *simplifyfactor*, a [parameter](/parameter "wikilink") indicating
for which distance points are combined. No metric needs to be configured
for the *simplifyfactor,* it is using the [metric](/metric "wikilink")
of the [coordinate system](/coordinate_system "wikilink").

The *bg_* prefix of the function name indicates that the implementation
of operator uses [boost
geometry](https://www.boost.org/doc/libs/1_80_0/libs/geometry/doc/html/index.html)
library, more specifically, the
[simplify](https://www.boost.org/doc/libs/1_80_0/libs/geometry/doc/html/geometry/reference/algorithms/simplify/simplify_3.html)
function.

## applies to

-   [attribute](/attribute "wikilink") *arc_data_item* with an point
    [value type](/value_type "wikilink")
-   [parameter](/parameter "wikilink") simplifyfactor with a
    [float64](/float64 "wikilink") [value type](/value_type "wikilink")

## conditions

1.  The [composition](/composition "wikilink") type of the
    *arc_data_item* item needs to be arc.
2.  The order of points in the *arc_data_item* needs to be clockwise for
    exterior bounds and counter clockwise for holes in polygons
    (right-hand-rule).

## since version

8.031

## example

[`attribute`](/attribute "wikilink")<fpoint>` geometry_simplified (polygon, district) := `**`bg_simplify_linestring`**`(road/geometry, 10.0);`