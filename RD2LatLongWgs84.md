---
title: RD2LatLongWgs84
permalink: /RD2LatLongWgs84/
---

*[Geometric functions](/Geometric_functions "wikilink") RD2LatLongWgs84*

## syntax

-   RD2LatLongWgs84(*geometry*, *value type*)

## definition

RD2LatLongWgs84(*geometry*, *value type*) converts the
[geometry](/geometry "wikilink") [argument](/argument "wikilink"),
expressed in the [Dutch RD coordinate
system](http://nl.wikipedia.org/wiki/RijksdriehoekscoB6rdinaten) towards
the [Wgs84](http://en.wikipedia.org/wiki/World_Geodetic_System)
projection of the [LatLong coordinate
system](http://en.wikipedia.org/wiki/Geographic_coordinate_system).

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

[`attribute`](/attribute "wikilink")<dpoint>` district_LatLongWgs84 (DDomain, polygon) := `**`RD2LatLongWgs84`**`(district_rd, dpoint);`

|                         |                                     |                           |
|-------------------------|-------------------------------------|---------------------------|
| district_rd             |                                     | **district_LatLongWgs84** |
| {21: {403025, 113810}{4 | **{21: {51.6145901, 4.7924961}{51** |                           |
| {17: {400990, 113269}{4 | **{17: {51.5962592, 4.7849284}{51** |                           |
| {19: {401238, 115099}{4 | **{19: {51.5986213, 4.8113099}{51** |                           |

*DDomain, nr of rows = 3*

## see also

-   [LatLongWgs842RD](/LatLongWgs842RD "wikilink")
-   [RD2LatLongGE](/RD2LatLongGE "wikilink")
-   [RD2LatLongEd50](/RD2LatLongEd50 "wikilink")
-   [RD2LatLong](/RD2LatLong "wikilink")