---
title: Arc2segm
permalink: /Arc2segm/
---

*[Geometric functions](/Geometric_functions "wikilink") arc2segm(ent)*

## syntax

-   arc2segm(*arc_polygon_dataitem*)

## definition

arc2segm(*arc_polygon_dataitem*) **divides** an [arc](/arc "wikilink")
or [polygon](/polygon "wikilink") [data item](/data_item "wikilink")
*arc_polygon_dataitem* **into [segments](/segment "wikilink")**.

The function results in a new [domain unit](/domain_unit "wikilink")
with two [subitems](/subitem "wikilink"):

1.  point: a [point](/point "wikilink") [data
    item](/data_item "wikilink") with the first point of each
    [segment](/segment "wikilink");
2.  nextpoint: a [point](/point "wikilink") [data
    item](/data_item "wikilink") with the last point of each
    [segment](/segment "wikilink").

## description

The arc2segm function is used to split up an arc geometry from which
intermediates need to become nodes in a network.

## applies to

[data item](/data_item "wikilink") *arc_polygon_dataitem* with fpoint or
dpoint [value type](/value_type "wikilink") and
[composition](/composition "wikilink") type arc or polygon.

## since version

5.15

## example

[`unit`](/unit "wikilink")<uint32>` segments := `**`arc2segm`**`(road/geometry);`

|                                                       |
|-------------------------------------------------------|
| road/geometry                                         |
| {2 {399246, 112631}{398599, 111866}}                  |
| {3 {398599, 111866}{399495, 111924} {401801, 111524}} |
| {2 {401529, 114921}{398584, 114823}}                  |

*domain Road, nr of rows = 3*

|                      |                      |
|----------------------|----------------------|
| **point**            | **nextpoint**        |
| **{399246, 112631}** | **{398599, 111866}** |
| **{398599, 111866}** | **{399495, 111924}** |
| **{399495, 111924}** | **{401801, 111524}** |
| **{401529, 114921}** | **{398584, 114823}** |

*domain segments, nr of rows = 4*