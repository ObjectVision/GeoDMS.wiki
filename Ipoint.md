---
title: Ipoint
permalink: /Ipoint/
---

*[Conversion functions](/Conversion_functions "wikilink") ipoint*

## concept

1.  ipoint is a Point(Group) [value type](/value_type "wikilink") with
    two coordinates of the 32 bits (4 bytes) signed integer [value
    type](/value_type "wikilink") ([int32](/int32 "wikilink")).
2.  ipoint() is a function converting other point [data
    items](/data_item "wikilink") or [units](/unit "wikilink") to the
    ipoint [value type](/value_type "wikilink").

The next topics on this page describe the ipoint() function.

## syntax

-   ipoint(*a*)

## definition

ipoint(*a*) converts the coordinates of a point
[item](/tree_item "wikilink") *a* to the **ipoint (int32 coordinates)**
[value type](/value_type "wikilink").

## applies to

-   [data item](/data_item "wikilink") or [unit](/unit "wikilink") with
    PointGroup [value type](/value_type "wikilink")

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<ipoint>` ipointA (ADomain) := `**`ipoint`**`(A);`

|                    |                        |             |
|--------------------|------------------------|-------------|
| A(*fpoint*)        |                        | **ipointA** |
| {0,0}              | **{0,0}**              |             |
| {1,1}              | **{1,1}**              |             |
| {1000000,10000000} | **{1000000,10000000}** |             |
| {-2.5, 2.5}        | **{-2, 2}**            |             |
| {99.9, 99.9}       | **{99,99}**            |             |

*ADomain, nr of rows = 5*