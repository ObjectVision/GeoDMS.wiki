---
title: Upper bound
permalink: /Upper_bound/
---

*[Geometric functions](/Geometric_functions "wikilink") upper_bound*

## syntax

-   upper_bound(*polygon_data_item*)

## definition

upper_bound(*polygon_data_item*) results in a [point](/point "wikilink")
[data item](/data_item "wikilink") with the **highest X and Y value** of
the points in the *polygon_data_item*.

In the Dutch [RD coordinate
system](https://nl.wikipedia.org/wiki/Rijksdriehoekscoördinaten), the
upper_bound is the top right coordinate.

## applies to

Point [data item](/data_item "wikilink") *polygon_data_item* with fpoint
or dpoint [value type](/value_type "wikilink") and
[composition](/composition "wikilink") type polygon

## since version

5.15

## example

[attribute](/attribute "wikilink")<point_rd> ub (district) :=
**upper_bound**(district/geometry);

|                        |                      |        |
|------------------------|----------------------|--------|
| district/geometry      |                      | **ub** |
| {21 {403025, 113810}{4 | **{403552, 113810}** |        |
| {17 {400990, 113269}{4 | **{401597, 113291}** |        |
| {19 {401238, 115099}{4 | **{401642, 115164}** |        |

*domain district, nr of rows = 3*

## see also

-   [lower_bound](/lower_bound "wikilink")
-   [center_bound](/center_bound "wikilink")