---
title: Lower bound
permalink: /Lower_bound/
---

*[Geometric functions](/Geometric_functions "wikilink") lower_bound*

## syntax

-   lower_bound(*polygon_data_item*)

## definition

lower_bound(*polygon_data_item*) results in a [point](/point "wikilink")
[data item](/data_item "wikilink") with the **lowest X and Y value** of
the points in the *polygon_data_item*.

In the Dutch [RD coordinate
system](https://nl.wikipedia.org/wiki/Rijksdriehoekscoördinaten), the
lower_bound is the bottom left coordinate.

## applies to

Point [data item](/data_item "wikilink") *polygon_data_item* with fpoint
or dpoint [value type](/value_type "wikilink") and
[composition](/composition "wikilink") type polygon

## since version

5.15

## example

[attribute](/attribute "wikilink")<point_rd> lb (district) :=
**lower_bound**(district/geometry);

|                        |                      |        |
|------------------------|----------------------|--------|
| district/geometry      |                      | **lb** |
| {21 {403025, 113810}{4 | **{402428, 112312}** |        |
| {17 {400990, 113269}{4 | **{400817, 112176}** |        |
| {19 {401238, 115099}{4 | **{400888, 112888}** |        |

*domain district, nr of rows = 3*

## see also

-   [upper_bound](/upper_bound "wikilink")
-   [center_bound](/center_bound "wikilink")