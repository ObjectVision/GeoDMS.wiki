---
title: Upoint
permalink: /Upoint/
---

*[Conversion functions](/Conversion_functions "wikilink") upoint*

## concept

1.  upoint is a Point(Group) [value type](/value_type "wikilink") with
    two coordinates of the 32 bits (4 bytes) unsigned integer [value
    type](/value_type "wikilink") ([uint32](/uint32 "wikilink")).
2.  upoint() is a function converting other point [data
    items](/data_item "wikilink") or [units](/unit "wikilink") to the
    upoint [value type](/value_type "wikilink").

The next topics on this page describe the upoint() function.

## syntax

-   upoint(*a*)

## definition

upoint(*a*) converts the coordinates of a point
[item](/tree_item "wikilink") *a* to the **upoint (uint32 coordinates)**
[value type](/value_type "wikilink").

## applies to

-   [data item](/data_item "wikilink") or [unit](/unit "wikilink") with
    PointGroup [value type](/value_type "wikilink")

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<upoint>` upointA (ADomain) := `**`upoint`**`(A);`

|                    |                        |             |
|--------------------|------------------------|-------------|
| A(*fpoint*)        |                        | **upointA** |
| {0,0}              | **{0,0}**              |             |
| {1,1}              | **{1,1}**              |             |
| {1000000,10000000} | **{1000000,10000000}** |             |
| {-2.5, 2.5}        | **null**               |             |
| {99.9, 99.9}       | **{99,99}**            |             |

*ADomain, nr of rows = 5*