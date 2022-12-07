---
title: Area
permalink: /Area/
---

*[Geometric functions](/Geometric_functions "wikilink") area*

## syntax

-   area(*polygon_dataitem*, *valuesunit*)

## definition

area(*polygon_dataitem*, *valuesunit*) calculates the **surface** of the
polygon_dataitem [argument](/argument "wikilink").

The resulting [values unit](/values_unit "wikilink") is configured as
second [argument](/argument "wikilink").

## description

The resulting area values need to be positive, if the values are
negative it means the order of points in the
[polygon](/polygon "wikilink") [geometry](/geometry "wikilink") is not
according to the following rules:

The order of points in a sequence needs to be clockwise for exterior
bounds and counter clockwise for holes in polygons (right-hand-rule)

## applies to

-   [polygon](/polygon "wikilink") [data item](/data_item "wikilink")
    polygon_dataitem with fpoint or dpoint [value
    type](/value_type "wikilink") and
    [composition](/composition "wikilink") type polygon.

## conditions

The [metric](/metric "wikilink") of the
[valuesunit](/values_unit "wikilink") [argument](/argument "wikilink")
must match with the square of the [metric](/metric "wikilink") of the
coordinates in the coordinate system.

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<m2>` surface (district) := `**`area`**`(district/geometry, m2);`

|                         |             |             |
|-------------------------|-------------|-------------|
| district/geometry       |             | **surface** |
| {21 {403025, 113810}{4  | **1003100** |             |
| {17 {400990, 113269}{4  | **474460**  |             |
| {19 {401238, 115099}{4} | **1246460** |             |

*domain district, nr of rows = 3*