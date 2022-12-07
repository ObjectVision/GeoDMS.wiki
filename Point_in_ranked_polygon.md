---
title: Point in ranked polygon
permalink: /Point_in_ranked_polygon/
---

*[Geometric functions](/Geometric_functions "wikilink")
point_in_ranked_polygon*

## syntax

-   point_in_ranked_polygon(*point_data_item*, *polygon_data_item*,
    *rank_data_item*)

## definition

point_in_ranked_polygon(*point_data_item*, *polygon_data_item*,
*rank_data_item*) results for each point of the *point_data_item* in a
[relation](/relation "wikilink") towards the
[domain](/domain_unit "wikilink") of the *polygon_data_item* **in which
the point is located**.

The resulting [values unit](/values_unit "wikilink") is the [domain
unit](/domain_unit "wikilink") of the *polygon_data_item*.

If a point is not located in any polygon, the function results in a
[null](/null "wikilink") value. If a point is located in multiple
polygons, the function results in the polygon with the lowest
*rank_data_item* value.

## description

The *rank_data_item* argument is used to make an explicit choice for a
polygon, if a point is located in multiple polygons. Therefore the rank
values need to distinguish the different polygons. If a constant is used
as rank value, the point_in_ranked_polygon results in the same values as
the [point_in_polygon](/point_in_polygon "wikilink") function.

## applies to

-   a [data item](/data_item "wikilink") *point_data_item* with Point
    [value type](/value_type "wikilink")
-   a [data item](/data_item "wikilink") *polygon_data_item* with
    [composition](/composition "wikilink") type polygon and Point [value
    type](/value_type "wikilink")
-   a [data item](/data_item "wikilink") *rank_data_item* with a uint8,
    (u)int32, flot32 or float64 [value type](/value_type "wikilink")

## since version

8.036

## example

[`attribute`](/attribute "wikilink")<district>` district_rel (ADomain) := `**`point_in_ranked_polygon`**`(Adomain/point, district/geometry, district/rank);`

|                  |          |                  |
|------------------|----------|------------------|
| point            |          | **district_rel** |
| {401331, 115135} | **3**    |                  |
| {399476, 111803} | **2**    |                  |
| {399289, 114903} | **1**    |                  |
| {401729, 111353} | **5**    |                  |
| {398696, 111741} | **null** |                  |

*ADomain, nr of rows = 5*

|                                                                 |               |
|-----------------------------------------------------------------|---------------|
| District/geometry                                               | District/rank |
| <span style="font-style: normal">{21:{403025, 113810},{4</span> | 2             |
| <span style="font-style: normal">{17:{400990, 113269},{4</span> | 1             |
| <span style="font-style: normal">{19:{403128, 115099},{4</span> | 7             |
| <span style="font-style: normal">{23:{402174, 113703},{4</span> | 4             |
| <span style="font-style: normal">{30:{401531, 114646},{4</span> | 6             |
| {13:{402757, 114546},{4                                         | 5             |
| {54:(405282, 113562},{4                                         | 3             |

*domain District, nr of rows = 7*

## see also

-   [point_in_polygon](/point_in_polygon "wikilink")
-   [point_in_all_polygons](/point_in_all_polygons "wikilink")