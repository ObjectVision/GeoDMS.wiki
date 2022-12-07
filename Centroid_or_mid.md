---
title: Centroid or mid
permalink: /Centroid_or_mid/
---

*[Geometric functions](/Geometric_functions "wikilink") centroid_or_mid*

## syntax

-   centroid_or_mid(*polygon_dataitem*)

## definition

centroid_or_mid(*polygon_dataitem*) results in a
[point](/point "wikilink") [data item](/data_item "wikilink") with

1.  the **centroid** if it is located in the
    [polygon](/polygon "wikilink")
2.  or else the **mid**-point of the polygon_dataitem
    [argument](/argument "wikilink").

## description

The centroid_or_mid function results in the centroid if it is located
within the [polygon](/polygon "wikilink") or else in the mid of the
polygon.

## applies to

Point [data item](/data_item "wikilink") *polygon_dataitem* with fpoint
or dpoint [value type](/value_type "wikilink") and
[composition](/composition "wikilink") type polygon

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<point_rd>` centroid_or_mid (district) := `**`centroid_or_mid`**`(district/geometry);`

|                        |                      |                     |
|------------------------|----------------------|---------------------|
| district/geometry      |                      | **centroid_or_mid** |
| {21 {403025, 113810}{4 | **{402955, 113049}** |                     |
| {17 {400990, 113269}{4 | **{401159, 112704}** |                     |
| {19 {401238, 115099}{4 | **{401268, 114017}** |                     |

*domain district, nr of rows = 3*

## see also

-   [centroid](/centroid "wikilink")