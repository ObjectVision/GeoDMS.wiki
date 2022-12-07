---
title: PointRow
permalink: /PointRow/
---

*[Geometric functions](/Geometric_functions "wikilink") PointRow*

## syntax

-   PointRow(*point_dataitem*)

## definition

PointRow(*point_dataitem*) results in a [data
item](/data_item "wikilink") with the **row numbers** of the
*point_dataitem* [point](/point "wikilink") [data
item](/data_item "wikilink").

## applies to

[point](/point "wikilink") [data item](/data_item "wikilink")
*point_dataitem* with a Point [value type](/value_type "wikilink")

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<float32>` PointRowXY (ADomain) := `**`PointRow`**`(pointXY);`

|                  |            |                |
|------------------|------------|----------------|
| pointXY          |            | **PointRowXY** |
| {401331, 115135} | **401331** |                |
| {399476, 111803} | **399476** |                |
| {399289, 114903} | **399289** |                |
| {401729, 111353} | **401729** |                |
| {398696, 111741} | **398696** |                |

*ADomain, nr of rows = 5*

## see also

-   [PointCol](/PointCol "wikilink")