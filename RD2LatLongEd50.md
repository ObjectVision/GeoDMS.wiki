---
title: RD2LatLongEd50
permalink: /RD2LatLongEd50/
---

*[Geometric functions](/Geometric_functions "wikilink") RD2LatLongEd50*

## syntax

-   RD2LatLongEd50(*geometry*, *value type*)

## definition

RD2LatLongEd50(*geometry*, *value type*) converts the
[geometry](/geometry "wikilink") [argument](/argument "wikilink"),
expressed in the [Dutch RD coordinate
system](http://nl.wikipedia.org/wiki/RijksdriehoekscoB6rdinaten) towards
the [Ed50 projection](https://en.wikipedia.org/wiki/ED50) of the
[LatLong coordinate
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

[`attribute`](/attribute "wikilink")<dpoint>` district_LatLongEd50(DDomain, polygon) := `**`RD2LatLongEd50`**`(district_rd, dpoint);`

|                         |                                     |                          |
|-------------------------|-------------------------------------|--------------------------|
| district_rd             |                                     | **district_LatLongEd50** |
| {21: {403025, 113810}{4 | **{21: {51.6153922, 4.7937585}{51** |                          |
| {17: {400990, 113269}{4 | **{17: {51.5970619, 4.7861904}{51** |                          |
| {19: {401238, 115099}{4 | **{19: {51.5994237, 4.8125713}{51** |                          |

*DDomain, nr of rows = 3*

## see also

-   [RD2LatLongWgs84](/RD2LatLongWgs84 "wikilink")
-   [LatLongWgs842RD](/LatLongWgs842RD "wikilink")
-   [RD2LatLongGE](/RD2LatLongGE "wikilink")
-   [RD2LatLong](/RD2LatLong "wikilink")