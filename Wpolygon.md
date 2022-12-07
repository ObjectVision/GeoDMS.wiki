---
title: Wpolygon
permalink: /Wpolygon/
---

*[Conversion functions](/Conversion_functions "wikilink") wpolygon*

## syntax

-   wpolygon*(a*)

## definition

wpolygon(*a*) converts the coordinates of a point
[item](/tree_item "wikilink") *a* with a sequence of points
([arc](/arc "wikilink") or [polygon](/polygon "wikilink")) to the
**wpoint (uint16 coordinates)** [value type](/value_type "wikilink").

## applies to

-   [data item](/data_item "wikilink") with Point [value
    type](/value_type "wikilink") and [composition
    type](/composition "wikilink") [arc](/arc "wikilink") or
    [polygon](/polygon "wikilink")

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<spoint>` wpolygonA (SDomain, polygon) := `**`wpolygon`**`(A);`

|                                              |                                          |               |
|----------------------------------------------|------------------------------------------|---------------|
| A(*fpolygon*)                                |                                          | **wpolygonA** |
| {2:{0,0},{1,1}}                              | **{2:{0,0},{1,1}}**                      |               |
| {3: {1E+007,1E+007},{-2.5,-2.5},{99.9,99.9}} | **{3: {null,null},{null,null},{99,99}}** |               |