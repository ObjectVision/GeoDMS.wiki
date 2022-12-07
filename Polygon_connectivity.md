---
title: Polygon connectivity
permalink: /Polygon_connectivity/
---

*[Geometric functions](/Geometric_functions "wikilink")
polygon_connectivity*

[left](/File:Polygon_connectivity_w200.png "wikilink")

## syntax

-   polygon_connectivity(*polygon_data_item*)

## definition

polygon_connectivity(*polygon_data_item*) results in a new uint32
[domain unit](/domain_unit "wikilink") with **one entry for each
'connection**' in the *polygon_data_item*
[argument](/argument "wikilink").

A 'connection' is defined as two polygons having at least one common
interior point.

## description

The function results in an F1 and F2 [attribute](/attribute "wikilink")
with [relations](/relation "wikilink") to the [domain
unit](/domain_unit "wikilink") of the *polygon_data_item*
[attribute](/attribute "wikilink").

The [relations](/relation "wikilink") indicate which connections exists,
each connection only occurs once (a connection between polygon 0 and 1
only occurs as F1: 0 and F2: 1 and not vice versa).

Use the [multiply](/Mul_(overlap) "wikilink") operator for
[polygons](/polygon "wikilink") to calculate the overlap between
connected polygons.

## applies to

[attribute](/attribute "wikilink") *polygon_data_item* with an ipoint or
spoint [value type](/value_type "wikilink").

## conditions

1.  The [composition](/composition "wikilink") type of the
    *polygon_data_item* [argument](/argument "wikilink") needs to be
    polygon.
2.  The order of the points in *polygon_data_item* needs to be clockwise
    for exterior bounds and counter clockwise for holes in polygons
    (right-hand-rule).

## since version

7.135

## example

`unit`<uint32>` connection := `**`polygon_connectivity`**`(district/geometry);`

|     |     |
|-----|-----|
| F1  | F2  |
| 0   | 3   |
| 0   | 5   |
| 0   | 6   |
| 1   | 2   |
| 1   | 3   |
| 1   | 6   |
| 2   | 3   |
| 2   | 4   |
| 2   | 6   |
| 3   | 4   |
| 3   | 5   |
| 3   | 6   |
| 4   | 5   |

*domain connection, nr of rows = 13*