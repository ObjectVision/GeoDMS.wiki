---
title: Mul (overlap)
permalink: /Mul_(overlap)/
---

*[Geometric functions](/Geometric_functions "wikilink") mul (overlap)*

[left](/File:Polygon_multiply_w440.png "wikilink")

## syntax

-   mul(*polygon_data_itemA*, *polygon_data_itemB*)
-   *polygon_data_itemA* \* *polygon_data_itemB*

## definition

mul(*polygon_data_itemA*, *polygon_data_itemB*) or *polygon_data_itemA*
\* *polygon_data_itemB* results in a new [polygon](/polygon "wikilink")
[data item](/data_item "wikilink") with the **overlap** of the
*polygon_data_itemA* and *polygon_data_itemB*.

The left part of the figure illustrates the
[arguments](/argument "wikilink"): *polygon_data_itemA* and
*polygon_data_itemA*.

The resulting polygon (right side of the image) is the overlap of the
original square (*polygon_data_itemA*) and the ditstricts
*polygon_data_itemB*.

## description

Use the [polygon_connectivity](/polygon_connectivity "wikilink")
function to find out which polygons are connected.

Use the [area](/area "wikilink") function on the results of the
multiplied polygons to find out the size of the overlap.

## applies to

[data items](/data_item "wikilink") *polygon_data_itemA* and
*polygon_data_itemB* with an ipoint or spoint [value
type](/value_type "wikilink").

## conditions

1.  The [composition](/composition "wikilink") type of the
    [arguments](/argument "wikilink") needs to be polygon.
2.  The [domain](/domain_unit "wikilink") of the
    [arguments](/argument "wikilink") must match of be
    [void](/void "wikilink").

## since version

7.112

## example

[`parameter`](/parameter "wikilink")<ipoint>` geometry (poly) := square/geometry[0] `**`*`**` union_polygon/geometry;`

## see also

-   [sub (difference)](/sub_(difference) "wikilink")
-   [mul](/mul "wikilink")