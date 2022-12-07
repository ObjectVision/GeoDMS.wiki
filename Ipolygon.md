---
title: Ipolygon
permalink: /Ipolygon/
---

*[Conversion functions](/Conversion_functions "wikilink") ipolygon*

## syntax

-   ipolygon(*a*)

## definition

ipolygon(*a*) converts the coordinates of a point
[item](/tree_item "wikilink") *a* with a sequence of points
([arc](/arc "wikilink") or [polygon](/polygon "wikilink")) to the
**ipoint (int32 coordinates)** [value type](/value_type "wikilink").

## applies to

-   [data item](/data_item "wikilink") with Point [value
    type](/value_type "wikilink") and [composition
    type](/composition "wikilink") [arc](/arc "wikilink") or
    [polygon](/polygon "wikilink")

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<spoint>` ipolygonA (SDomain, polygon) := `**`ipolygon`**`(A);`

|                                              |                                            |               |
|----------------------------------------------|--------------------------------------------|---------------|
| A(*fpolygon*)                                |                                            | **ipolygonA** |
| {2:{0,0},{1,1}}                              | **{2:{0,0},{1,1}}**                        |               |
| {3: {1E+007,1E+007},{-2.5,-2.5},{99.9,99.9}} | **{3: {9999999,9999999},{-2,-2},{99,99}}** |               |