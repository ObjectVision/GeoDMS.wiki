---
title: Connect neighbour
permalink: /Connect_neighbour/
---

*[Network functions](/Network_functions "wikilink") connect_neighbour*

## syntax

-   connect_neighbour(*point_dataitem*)
-   connect_neighbour(*point_dataitem*, *relation*)

## definition

The connect_neighbour(*point_dataitem* ) results in
[relation](/relation "wikilink") for and towards the [domain
unit](/domain_unit "wikilink") of the *point_dataitem*, referring to the
**nearest point** in the *point_dataitem***not being the point itself.**

The connect_neighbour function(point_geom, partioning ) results in
[relation](/relation "wikilink") for and towards the [domain
unit](/domain_unit "wikilink") of the *point_dataitem*, referring to the
nearest point in the *point_dataitem* not being the point itself and
being a point within the *[relation](/relation "wikilink")* .

## description

The connect_neighbour is a special variant of the first variant of the
[connect](/connect "wikilink") function.

The connect(*point_dataitem*, *point_dataitem*) function results in a
[relation](/relation "wikilink") to the nearest point, usually the same
point. The connect_neighbour function results in the
[relation](/relation "wikilink") to the nearest point, nog being the
same point.

## applies to

-   [data item](/data_item "wikilink") *point_dataitem* with Point
    [value type](/value_type "wikilink").

## conditions

The [domain unit](/domain_unit "wikilink") of
[arguments](/argument "wikilink") *point_dataitem* and *relation* must
match.

## since version

7.047

## example

[`attribute`](/attribute "wikilink")<origin>` origin_rel (origin) := `**`connect_neighbour`**`(origin/geometry);`

|                  |       |                |
|------------------|-------|----------------|
| origin/geometry  |       | **origin_rel** |
| {401331, 115135} | **2** |                |
| {399476, 111803} | **4** |                |
| {399289, 114903} | **0** |                |
| {401729, 111353} | **1** |                |
| {398696, 111741} | **1** |                |

*domain origin, nr of rows = 5*

## see also

-   [connect](/connect "wikilink")