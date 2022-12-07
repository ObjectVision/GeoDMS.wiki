---
title: LatLongWgs842RD
permalink: /LatLongWgs842RD/
---

*[Geometric functions](/Geometric_functions "wikilink") LatLongWgs842RD*

## syntax

-   LatLongWgs842RD(*geometry*, *value type*)

## definition

LatLongWgs842RD(*geometry*, *value type*) converts the
[geometry](/geometry "wikilink") [argument](/argument "wikilink"),
expressed in the [LatLong coordinate
system](https://en.wikipedia.org/wiki/Geographic_coordinate_system)
towards the [Dutch RD coordinate
system](http://nl.wikipedia.org/wiki/RijksdriehoekscoB6rdinaten)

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

[`attribute`](/attribute "wikilink")<dpoint>` district_rd (DDomain, polygon) := `**`LatLongWgs842RD`**`(district_LatLong, dpoint);`

|                                 |                             |                 |
|---------------------------------|-----------------------------|-----------------|
| district_LatLong                |                             | **district_rd** |
| {21: {51.6145901, 4.7924961}{51 | **{21: {403025, 113810}{4** |                 |
| {17: {51.5962592, 4.7849284}{51 | **{17: {400990, 113269}{4** |                 |
| {19: {51.5986213, 4.8113099}{51 | **{19: {401238, 115099}{4** |                 |

*DDomain, nr of rows = 3*

## see also

-   [RD2LatLongWgs84](/RD2LatLongWgs84 "wikilink")
-   [RD2LatLongGE](/RD2LatLongGE "wikilink")
-   [RD2LatLongEd50](/RD2LatLongEd50 "wikilink")
-   [RD2LatLong](/RD2LatLong "wikilink")