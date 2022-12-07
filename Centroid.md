---
title: Centroid
permalink: /Centroid/
---

*[Geometric functions](/Geometric_functions "wikilink") centroid*

## syntax

-   centroid(*polygon_dataitem*)

## definition

centroid(*polygon_dataitem*) results in a [point](/point "wikilink")
[data item](/data_item "wikilink") with the **centroid** of the
*polygon_dataitem* [argument](/argument "wikilink").

## description

The centroid of a [polygon](/polygon "wikilink") does not have to be
located within the polygon. Use the
[centroid_or_mid](/centroid_or_mid "wikilink") function to find a point
always located within the polygon.

## applies to

-   point [data item](/data_item "wikilink") polygon_dataitem with
    fpoint or dpoint [value type](/value_type "wikilink") and
    [composition](/composition "wikilink") type polygon

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<point_rd>` centroid (district) := `**`centroid`**`(district/geometry);`

|                        |                      |              |
|------------------------|----------------------|--------------|
| district/geometry      |                      | **centroid** |
| {21 {403025, 113810}{4 | **{402955, 113049}** |              |
| {17 {400990, 113269}{4 | **{401159, 112704}** |              |
| {19 {401238, 115099}{4 | **{401268, 114017}** |              |

*domain district, nr of rows = 3*

## see also

-   [centroid_or_mid](/centroid_or_mid "wikilink")