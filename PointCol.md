---
title: PointCol
permalink: /PointCol/
---

*[Geometric functions](/Geometric_functions "wikilink") PointCol*

## syntax

-   PointCol(*point_dataitem*)

## definition

PointCol(*point_dataitem*) results in a [data
item](/data_item "wikilink") with the **column numbers** of the
*point_dataitem* [point](/point "wikilink") [data
item](/data_item "wikilink").

## applies to

[point](/point "wikilink") [data item](/data_item "wikilink")
*point_dataitem* with a Point [value type](/value_type "wikilink")

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<float32>` PointColXY (ADomain) := `**`PointCol`**`(pointXY);`

|                  |            |                |
|------------------|------------|----------------|
| pointXY          |            | **PointColXY** |
| {401331, 115135} | **115135** |                |
| {399476, 111803} | **111803** |                |
| {399289, 114903} | **114903** |                |
| {401729, 111353} | **111353** |                |
| {398696, 111741} | **111741** |                |

*ADomain, nr of rows = 5*

## see also

-   [PointRow](/PointRow "wikilink")