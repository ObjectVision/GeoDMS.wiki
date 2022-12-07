---
title: Connect info
permalink: /Connect_info/
---

*[Network functions](/Network_functions "wikilink") connect_info*

## syntax

-   connect_info(*arcs*, *points, \[optional\] maxSqrDist*)
-   dist_info(*arcs*, *points, \[optional\] maxSqrDist*)

## definition

The connect_info(*arcs*, *points*) function is used to get
**information** for each entry in the [domain](/domain_unit "wikilink")
of attribute *points* on how the [connect](/connect "wikilink") function
(second variant) results in a **connection** to the attribute *arcs*.

The connect_info has the same [arguments](/argument "wikilink") as the
[connect](/connect "wikilink") function.

The connect_info results in a [container](/container "wikilink") with a
set of [attributes](/attribute "wikilink") for the same [domain
unit](/domain_unit "wikilink") as the *points*.

The result contains the following [attributes](/attribute "wikilink"):

-   dist: the distance between the point from the *points* and the
    CutPoint on the arc/polygon outline from the *arcs*;
-   ArcID: the [relation](/relation "wikilink") for each entry of the
    [domain unit](/domain_unit "wikilink") of the *points* to the
    connected arc of the *arcs* [domain unit](/domain_unit "wikilink");
-   CutPoint: The coordinate of the connection point on the arcs;
-   InArc: true if the CutPoint is not the first or last point
-   InSegm, true if the CutPoint is not an (intermediate or final) point
    of the sequence of points.
-   SegmID, id of the segment in the arc to which the point is
    connected.

## description

The *arcs* should contain unique geometries. Use the
[unique](/unique "wikilink") function to make a [domain
unit](/domain_unit "wikilink") with unique geometries.

## applies to

-   [data items](/data_item "wikilink") *arcs* and *points* with fpoint
    or dpoint [value type](/value_type "wikilink")
-   [data item](/data_item "wikilink") *arcs* with
    [composition](/composition "wikilink") type arc or polygon. Be ware,
    if you connect points to polygons, use a [split
    polygon](/split_polygon "wikilink") to avoid connecting to segments
    that separate different rings (lakes or islands) in a polygon.

## conditions

The [values type](/value_type "wikilink") of *arcs* and *points* must
match.

## since version

5.15

## example

[`container`](/container "wikilink")` location2road := `**`connect_info`**`(road/geometry, location/geometry);`

|                                                       |
|-------------------------------------------------------|
| road/geometry                                         |
| {2 {399246, 112631}{398599, 111866}}                  |
| {3 {398599, 111866}{399495, 111924} {401801, 111524}} |
| {2 {401529, 114921}{398584, 114823}}                  |

*domain road, nr of rows = 3*

|                   |
|-------------------|
| location/geometry |
| {398600, 114903}  |
| {398696, 111741}  |
| {399138, 112601}  |
| {399289, 114903}  |
| {399476, 111803}  |
| {401331, 115135}  |
| {401729, 111353}  |
| {401729, 112156}  |

*domain location, nr of rows = 8*

|            |           |                      |           |            |            |
|------------|-----------|----------------------|-----------|------------|------------|
| **dist**   | **ArcID** | **CutPoint**         | **InArc** | **InSegm** | **SegmID** |
| **79.42**  | **2**     | **{398603, 114824}** | **True**  | **True**   | **0**      |
| **131.00** | **1**     | **{398688, 111872}** | **True**  | **True**   | **0**      |
| **63.09**  | **0**     | **{399186, 112560}** | **True**  | **True**   | **0**      |
| **56.51**  | **2**     | **{399291, 114847}** | **True**  | **True**   | **0**      |
| **119.52** | **1**     | **{399468, 111922}** | **True**  | **True**   | **0**      |
| **220.47** | **2**     | **{401338, 114915}** | **True**  | **True**   | **0**      |
| **180.79** | **1**     | **{401760, 111531}** | **True**  | **True**   | **1**      |
| **610.40** | **1**     | **{401625, 111555}** | **True**  | **True**   | **1**      |

*domain location, nr of rows = 8*

## see also

-   [connect](/connect "wikilink")
-   [connect_info_eq](/connect_info_eq "wikilink")
-   [connect_info_ne](/connect_info_ne "wikilink")