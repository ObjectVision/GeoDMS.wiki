---
title: RD2LatLongGE
permalink: /RD2LatLongGE/
---

*[Geometric functions](/Geometric_functions "wikilink") RD2LatLongGE*

## syntax

-   RD2LatLongGE(*geometry*, *value type*)

## definition

RD2LatLongGE(*geometry*, *value type*) converts the
[geometry](/geometry "wikilink") [argument](/argument "wikilink"),
expressed in the [Dutch RD coordinate
system](http://nl.wikipedia.org/wiki/RijksdriehoekscoB6rdinaten) towards
the [Wgs84](http://en.wikipedia.org/wiki/World_Geodetic_System)
projection used in [Google
Earth](https://en.wikipedia.org/wiki/Google_Earth) ([Wgs84
projection](https://en.wikipedia.org/wiki/World_Geodetic_System) with a
lineair correction)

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

[`attribute`](/attribute "wikilink")<dpoint>` district_LatLongGE(DDomain, polygon) := `**`RD2LatLongGE`**`(district_rd, dpoint);`

|                         |                                     |                        |
|-------------------------|-------------------------------------|------------------------|
| district_rd             |                                     | **district_LatLongGE** |
| {21: {403025, 113810}{4 | **{21: {51.6146385, 4.7925546}{51** |                        |
| {17: {400990, 113269}{4 | **{17: {51.5963092, 4.7849878}{51** |                        |
| {19: {401238, 115099}{4 | **{19: {51.5986712, 4.8113673}{51** |                        |

*DDomain, nr of rows = 3*

## see also

-   [RD2LatLongWgs84](/RD2LatLongWgs84 "wikilink")
-   [LatLongWgs842RD](/LatLongWgs842RD "wikilink")
-   [RD2LatLongEd50](/RD2LatLongEd50 "wikilink")
-   [RD2LatLong](/RD2LatLong "wikilink")