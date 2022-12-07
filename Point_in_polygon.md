---
title: Point in polygon
permalink: /Point_in_polygon/
---

*[Geometric functions](/Geometric_functions "wikilink")
point_in_polygon*

## syntax

-   point_in_polygon(*point_data_item*, *polygon_data_item*)

## definition

point_in_polygon(*point_data_item*, *polygon_data_item*) results for
each point of the *point_data_item* in a
[relation](/relation "wikilink") towards the
[domain](/domain_unit "wikilink") of the *polygon_data_item* **in which
the point is located**.

The resulting [values unit](/values_unit "wikilink") is the [domain
unit](/domain_unit "wikilink") of the *polygon_data_item*.

If a point is not located in any polygon, the function results in a
[null](/null "wikilink") value. If a point is located in multiple
polygons, the function results in the 'first'
[relation](/relation "wikilink") found. As the function uses a tile
specific spatial index, the concept of what is first is dependent on the
tile division. With the same tile division, the function is
deterministic, but if the tile division is changed this can influence
the results of this point_in_polygon function. If you want to explicitly
configure the ranking of the polygons in these cases, use the
[point_in_ranked_polygon](/point_in_ranked_polygon "wikilink") function.

## description

The point_in_polygon function was used in earlier versions of the
[GeoDMS](/GeoDMS "wikilink") to rasterize polygon data. Since version
6.025, it is advised to use the [poly2grid](/poly2grid "wikilink")
function for this purpose.

## applies to

-   a [data item](/data_item "wikilink") *point_data_item* with Point
    [value type](/value_type "wikilink")
-   a [data item](/data_item "wikilink") *polygon_data_item* with
    [composition](/composition "wikilink") type polygon and Point [value
    type](/value_type "wikilink")

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<district>` district_rel (ADomain) := `**`point_in_polygon`**`(Adomain/point, district/geometry);`

|                  |          |                  |
|------------------|----------|------------------|
| point            |          | **district_rel** |
| {401331, 115135} | **6**    |                  |
| {399476, 111803} | **4**    |                  |
| {399289, 114903} | **1**    |                  |
| {401729, 111353} | **5**    |                  |
| {398696, 111741} | **null** |                  |

*ADomain, nr of rows = 5*

|                                                                 |
|-----------------------------------------------------------------|
| District/geometry                                               |
| <span style="font-style: normal">{21:{403025, 113810},{4</span> |
| <span style="font-style: normal">{17:{400990, 113269},{4</span> |
| <span style="font-style: normal">{19:{403128, 115099},{4</span> |
| <span style="font-style: normal">{23:{402174, 113703},{4</span> |
| <span style="font-style: normal">{30:{401531, 114646},{4</span> |
| {13:{402757, 114546},{4                                         |
| {54:(405282, 113562},{4                                         |

*domain District, nr of rows = 7*

## see also

-   [point_in_ranked_polygon](/point_in_ranked_polygon "wikilink")
-   [point_in_all_polygons](/point_in_all_polygons "wikilink")