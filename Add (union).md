---
title: Add (union)
permalink: /Add_(union)/
---

*[Geometric functions](/Geometric_functions "wikilink") add (union)*

## syntax

-   add(*polygon_data_itemA*, *polygon_data_itemB*)
-   *polygon_data_itemA* + *polygon_data_itemB*

## description

add(*polygon_data_itemA*, *polygon_data_itemB*) or *polygon_data_itemA*
+ *polygon_data_itemB* results in a new multi
[polygon](/polygon "wikilink") [data item](/data_item "wikilink") with
the **union** of the two *polygon_data_itemA* and *polygon_data_itemA*
[data items](/data_item "wikilink").

## applies to

[data items](/data_item "wikilink") *polygon_data_itemA* and
*polygon_data_itemA* with an ipoint or spoint [value
type](/value_type "wikilink").

## conditions

1.  The composition type of the [arguments](/argument "wikilink") needs
    to be polygon.
2.  The [domain](/domain_unit "wikilink") of the
    [arguments](/argument "wikilink") must match of be
    [void](/void "wikilink").

## since version

7.112

## example

[`parameter`](/parameter "wikilink")<ipoint>` NorthHolland (poly) := Land/geometry `**`+`**` Texel/geometry;`

## see also

-   [union polygon (dissolve)](/union_polygon_(dissolve) "wikilink")
-   [add](/add "wikilink")