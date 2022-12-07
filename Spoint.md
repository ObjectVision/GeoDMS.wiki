---
title: Spoint
permalink: /Spoint/
---

*[Conversion functions](/Conversion_functions "wikilink") spoint*

## concept

1.  spoint is a Point(Group) [value type](/value_type "wikilink") with
    two coordinates of the 16 bits (2 bytes) signed integer [value
    type](/value_type "wikilink") ([int16](/int16 "wikilink")).
2.  spoint() is a function converting other point [data
    items](/data_item "wikilink") or [units](/unit "wikilink") to the
    spoint [value type](/value_type "wikilink").

The next topics on this page describe the spoint() function.

## syntax

-   spoint(*a*)

## definition

spoint(*a*) converts the coordinates of a point
[item](/tree_item "wikilink") *a* to the **spoint (int16 coordinates)**
[value type](/value_type "wikilink").

## applies to

-   [data item](/data_item "wikilink") or [unit](/unit "wikilink") with
    PointGroup [value type](/value_type "wikilink")

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<spoint>` spointA (ADomain) := `**`spoint`**`(A);`

|                    |             |             |
|--------------------|-------------|-------------|
| A(*fpoint*)        |             | **spointA** |
| {0,0}              | **{0,0}**   |             |
| {1,1}              | **{1,1}**   |             |
| {1000000,10000000} | **null**    |             |
| {-2.5, 2.5}        | **{-2,2}**  |             |
| {99.9, 99.9}       | **{99,99}** |             |

*ADomain, nr of rows = 5*