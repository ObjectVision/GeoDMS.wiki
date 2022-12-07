---
title: Dpolygon
permalink: /Dpolygon/
---

*[Conversion functions](/Conversion_functions "wikilink") dpolygon*

## syntax

-   dpolygon(*a*)

## definition

dpolygon(*a*) converts the coordinates of a point
[item](/tree_item "wikilink") *a* with a sequence of points
([arc](/arc "wikilink") or [polygon](/polygon "wikilink")) to the
**dpoint (float64 coordinates)** [value type](/value_type "wikilink").

## applies to

-   [data item](/data_item "wikilink") with Point [value
    type](/value_type "wikilink") and [composition
    type](/composition "wikilink") [arc](/arc "wikilink") or
    [polygon](/polygon "wikilink")

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<spoint>` dpolygonA (SDomain, polygon) := `**`dpolygon`**`(A);`

|                                              |                                                  |               |
|----------------------------------------------|--------------------------------------------------|---------------|
| A(*dpolygon*)                                |                                                  | **dpolygonA** |
| {2:{0,0},{1,1}}                              | **{2:{0,0},{1,1}}**                              |               |
| {3: {1E+007,1E+007},{-2.5,-2.5},{99.9,99.9}} | **{3: {1E+007,1E+007},{-2.5,-2.5},{99.9,99.9}}** |               |