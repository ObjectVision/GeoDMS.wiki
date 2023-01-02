---
title: Sub (difference)
permalink: /Sub_(difference)/
---

*[Geometric functions](/Geometric_functions "wikilink") sub
(difference)*

[left](/File:Polygon_difference_w440.png "wikilink")

## syntax

-   sub(*polygon_data_itemA*, *polygon_data_itemB*)
-   *polygon_data_itemA* - *polygon_data_itemB*

## definition

sub(*polygon_data_itemA*, *polygon_data_itemB*) or *polygon_data_itemA*
- *polygon_data_itemB* results in a new [polygon](/polygon "wikilink")
[data item](/data_item "wikilink") with the **difference** of the two
[arguments](/argument "wikilink"): *polygon_data_itemA* and
*polygon_data_itemB*

The left part of the figure illustrates the
[arguments](/argument "wikilink"): *polygon_data_itemA* and
*polygon_data_itemB*.

The resulting polygon (right side of the image) is the original square
(*polygon_data_itemA*) minus the ditstrict *polygon_data_itemB*.

## description

The sub function can for example be used to create a mask polygon.

## applies to

[data items](/data_item "wikilink") *polygon_data_itemA* and
*polygon_data_itemB* with an ipoint or spoint [value
type](/value_type "wikilink").

## conditions

1.  The composition type of the [arguments](/argument "wikilink") items
    needs to be polygon.
2.  The domain of the [arguments](/argument "wikilink") must match of be
    [void](/void "wikilink").

## since version

7.112

## example

[`parameter`](/parameter "wikilink")<ipoint>` geometry (poly) := square/geometry[0] `**`-`**` union_polygon/geometry;`

## see also

-   [sub](/sub "wikilink")
-   [mul (overlap)](/mul_(overlap) "wikilink")