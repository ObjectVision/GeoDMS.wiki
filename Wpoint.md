---
title: Wpoint
permalink: /Wpoint/
---

*[Conversion functions](/Conversion_functions "wikilink") wpoint*

## concept

1.  wpoint is a Point(Group) [value type](/value_type "wikilink") with
    two coordinates of the 16 bits (2 bytes) unsigned integer [value
    type](/value_type "wikilink") ([uint16](/uint16 "wikilink")).
2.  wpoint() is a function converting other point [data
    items](/data_item "wikilink") or [units](/unit "wikilink") to the
    wpoint [value type](/value_type "wikilink").

The next topics on this page describe the wpoint() function.

## syntax

-   wpoint(*a*)

## definition

wpoint(*a*) converts the coordinates of a point
[item](/tree_item "wikilink") *a* to the **wpoint (uint16 coordinates)**
[value type](/value_type "wikilink").

## applies to

-   [data item](/data_item "wikilink") or [unit](/unit "wikilink") with
    PointGroup [value type](/value_type "wikilink")

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<wpoint>` wpointA (ADomain) := `**`wpoint`**`(A);`

|                    |             |             |
|--------------------|-------------|-------------|
| A(*fpoint*)        |             | **wpointA** |
| {0,0}              | **{0,0}**   |             |
| {1,1}              | **{1,1}**   |             |
| {1000000,10000000} | **null**    |             |
| {-2.5, 2.5}        | **null**    |             |
| {99.9, 99.9}       | **{99,99}** |             |

*ADomain, nr of rows = 5*