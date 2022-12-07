---
title: Dpoint
permalink: /Dpoint/
---

*[Conversion functions](/Conversion_functions "wikilink") dpoint*

## concept

1.  dpoint is a Point(Group) [value type](/value_type "wikilink") with
    two coordinates of the 64 bits (8 bytes) floating point [value
    type](/value_type "wikilink") ([float64](/float64 "wikilink")).
2.  dpoint() is a function converting other point [data
    items](/data_item "wikilink") or [units](/unit "wikilink") to the
    dpoint [value type](/value_type "wikilink").

The next topics on this page describe the dpoint() function.

## syntax

-   dpoint(*a*)

## definition

dpoint(*a*) converts the coordinates of a point
[item](/tree_item "wikilink") *a* to the **dpoint (float64
coordinates)** [value type](/value_type "wikilink").

## applies to

-   [data item](/data_item "wikilink") or [unit](/unit "wikilink") with
    PointGroup [value type](/value_type "wikilink")

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<dpoint>` dpointA (ADomain) := `**`dpoint`**`(A);`

|                    |                        |             |
|--------------------|------------------------|-------------|
| A(*dpoint*)        |                        | **dpointA** |
| {0,0}              | **{0,0}**              |             |
| {1,1}              | **{1,1}**              |             |
| {1000000,10000000} | **{1000000,10000000}** |             |
| {-2.5, 2.5}        | **{-2, 2}**            |             |
| {99.9, 99.9}       | **{99,99}**            |             |

*ADomain, nr of rows = 5*