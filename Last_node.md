---
title: Last node
permalink: /Last_node/
---

*[Network functions](/Network_functions "wikilink") last node*

## syntax

-   last_node(*arc_polygon_dataitem*)

## definition

last_node(*arc_polygon_dataitem*) results in a
[point](/point "wikilink") [data item](/data_item "wikilink") with the
coordinates of the **last point of an arc or polygon** of
[argument](/argument "wikilink") *arc_polygon_dataitem*.

## description

Use the [arc2segm](/arc2segm "wikilink") function to split an
[arc](/arc "wikilink") in [segments](/segment "wikilink").

## applies to

[data item](/data_item "wikilink") *arc_polygon_dataitem* with fpoint or
dpoint [value type](/value_type "wikilink") and
[composition](/composition "wikilink") type arc or polygon.

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<fpoint>` last_node (Road) := `**`last_node`**`(road/geometry);`

|                                                       |                      |               |
|-------------------------------------------------------|----------------------|---------------|
| road/geometry                                         |                      | **last_node** |
| {2 {399246, 112631}{398599, 111866}}                  | **{398599, 111866}** |               |
| {3 {398599, 111866}{399495, 111924} {401801, 111524}} | **{401801, 111524}** |               |
| {2 {401529, 114921}{398584, 114823}}                  | **{398584, 114823}** |               |

*domain Road, nr of rows = 3*

## see also

-   [first_node](/first_node "wikilink")