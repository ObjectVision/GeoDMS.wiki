---
title: Points2sequence
permalink: /Points2sequence/
---

*[Geometric functions](/Geometric_functions "wikilink") points2sequence*

## syntax

-   points2sequence(*point*)
-   points2sequence(*point*, *SequenceNr*)
-   points2sequence(*point*, *SequenceNr*, *ordinal*)
-   points2sequence_p(*point*)
-   points2sequence_ps(*point*, *SequenceNr*)
-   points2sequence_pso(*point*, *SequenceNr*, *ordinal*)
-   points2sequence_po(*point*, *ordinal*)

<!-- -->

-   points2polygon(*point*)
-   points2polygon(*point*, *SequenceNr*)
-   points2polygon(*point*, *SequenceNr*, *ordinal*)
-   points2polygon_p(*point*)
-   points2polygon_ps(*point*, *SequenceNr*)
-   points2polygon_pso(*point*, *SequenceNr*, *ordinal*)
-   points2polygon_po(*point*, *ordinal*)

## definition

-   points2sequence(*point*, *SequenceNr*, *ordinal*) and its variants
    result in a [point](/point "wikilink")
    [attribute](/attribute "wikilink") with
    [composition](/composition "wikilink") type arc or polygon.
-   points2polygon(*point*, *SequenceNr*, *ordinal*) and its variants
    result in a new [point](/point "wikilink")
    [attribute](/attribute "wikilink") with
    [composition](/composition "wikilink") type polygon:

Both function groups are used **to make
[arcs](/arc "wikilink")/[polygons](/polygon "wikilink")**, based on a
[data item](/data_item "wikilink") with points, a
[relation](/relation "wikilink") from the point towards the
[domain](/domain_unit "wikilink") of the resulting arcs/polygons and a
[data item](/data_item "wikilink") indicating the order of the points in
the resulting arcs/polygons.

They both have the following [arguments](/argument "wikilink"):

-   *point* = a [data item](/data_item "wikilink") with the points for
    the resulting arcs/polygons.
-   *SequenceNr* = an optional [relation](/relation "wikilink") towards
    the [domain](/domain_unit "wikilink") of the resulting
    arcs/polygons. If no *SequenceNr* is configured, the resulting [data
    item](/data_item "wikilink") with arc/polygons is a
    [parameter](/parameter "wikilink").
-   *ordinal* = an optional [data item](/data_item "wikilink") with the
    order of each point in the resulting arcs/polygons. If no ordinal is
    specified, the configuration order is used.

## applies to

-   [data item](/data_item "wikilink") *point* with a point [value
    type](/value_type "wikilink")
-   [data item](/data_item "wikilink") *SequenceNr* with as [values
    unit](/values_unit "wikilink") the [domain](/domain_unit "wikilink")
    of the resulting arcs/polygons.
-   [data item](/data_item "wikilink") *ordinal* with uint32 [value
    type](/value_type "wikilink")

## conditions

The [domain units](/domain_unit "wikilink") of all arguments must match.

## since version

5.15; variants available since 7.033

## example

[`attribute`](/attribute "wikilink")<fpoint>` roadgeometry (road, arc) := `**`points2sequence`**`(point, SequenceNr, ordinal);`

|                  |            |         |
|------------------|------------|---------|
| point            | SequenceNr | Ordinal |
| {399246, 112631} | 0          | 0       |
| {398599, 111866} | 0          | 1       |
| {398599, 111866} | 1          | 0       |
| {399495, 111924} | 1          | 1       |
| {401801, 111524} | 1          | 2       |
| {401529, 114921} | 2          | 0       |
| {398584, 114823} | 2          | 1       |

*domain RoadPointSet, nr of rows = 7*

|                                                          |
|----------------------------------------------------------|
| **roadgeometry**                                         |
| **{2 {399246, 112631}{398599, 111866}}**                 |
| **{3 {398599, 111866}{399495, 111924} {401801,111524}}** |
| **{2 {401529, 114921}{398584, 114823}}**                 |

*domain Road, nr of rows = 3*

## see also

-   [sequence2points](/sequence2points "wikilink")