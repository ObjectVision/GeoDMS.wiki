---
title: Fpoint
permalink: /Fpoint/
---

*[Conversion functions](/Conversion_functions "wikilink") fpoint*

## concept

1.  fpoint is a Point(Group) [value type](/value_type "wikilink") with
    two coordinates of the 32 bits (4 bytes) floating point [value
    type](/value_type "wikilink") ([float32](/float32 "wikilink")).
2.  fpoint() is a function converting other point [data
    items](/data_item "wikilink") or [units](/unit "wikilink") to the
    fpoint [value type](/value_type "wikilink").

The next topics on this page describe the fpoint() function.

## syntax

-   fpoint(*a*)

## definition

fpoint(*a*) converts the coordinates of a point
[item](/tree_item "wikilink") *a* to the **fpoint (float32
coordinates)** [value type](/value_type "wikilink").

## applies to

-   [data item](/data_item "wikilink") or [unit](/unit "wikilink") with
    PointGroup [value type](/value_type "wikilink")

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<fpoint>` fpointA (ADomain) := `**`fpoint`**`(A);`

|                    |                        |             |
|--------------------|------------------------|-------------|
| A(*fpoint*)        |                        | **fpointA** |
| {0,0}              | **{0,0}**              |             |
| {1,1}              | **{1,1}**              |             |
| {1000000,10000000} | **{1000000,10000000}** |             |
| {-2.5, 2.5}        | **{-2.5, 2.5}**        |             |
| {99.9, 99.9}       | **{99.9,99.9}**        |             |

*ADomain, nr of rows = 5*