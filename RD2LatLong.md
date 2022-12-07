---
title: RD2LatLong
permalink: /RD2LatLong/
---

*[Geometric functions](/Geometric_functions "wikilink") RD2LatLong*

## syntax

-   RD2LatLong(*geometry*, *value type*)

## definition

RD2LatLong(*geometry*, *value type*) converts the
[geometry](/geometry "wikilink") [argument](/argument "wikilink"),
expressed in the [Dutch RD coordinate
system](http://nl.wikipedia.org/wiki/RijksdriehoekscoB6rdinaten) towards
the [LatLong coordinate
system](https://en.wikipedia.org/wiki/Geographic_coordinate_system).

The second optional [argument](/argument "wikilink") is the *[value
type](/value_type "wikilink")* of the resulting [data
item](/data_item "wikilink").

## applies to

[data item](/data_item "wikilink") *geometry* and [value
type](/value_type "wikilink") with Point [value
type](/value_type "wikilink")

## since version

5.44

## example

[`attribute`](/attribute "wikilink")<dpoint>` district_LatLong (DDomain, polygon) := `**`RD2LatLong`**`(district_rd, dpoint);`

|                         |                                     |                      |
|-------------------------|-------------------------------------|----------------------|
| district_rd             |                                     | **district_LatLong** |
| {21: {403025, 113810}{4 | **{21: {51.6155134, 4.7928460}{51** |                      |
| {17: {400990, 113269}{4 | **{17: {51.5971804, 4.7852773}{51** |                      |
| {19: {401238, 115099}{4 | **{19: {51.5995428, 4.8116626}{51** |                      |

*DDomain, nr of rows = 3*

## see also

-   [RD2LatLongWgs84](/RD2LatLongWgs84 "wikilink")
-   [LatLongWgs842RD](/LatLongWgs842RD "wikilink")
-   [RD2LatLongGE](/RD2LatLongGE "wikilink")
-   [RD2LatLongEd50](/RD2LatLongEd50 "wikilink")