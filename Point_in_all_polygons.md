---
title: Point in all polygons
permalink: /Point_in_all_polygons/
---

*[Geometric functions](/Geometric_functions "wikilink")
point_in_all_polygons*

[left](/File:point_in_all_polygons.png "wikilink")

## syntax

-   point_in_all_polygons(*point_data_item*, *polygon_data_item*)

## definition

point_in_all_polygons(*point_data_item*, *polygon_data_item*) results in
a new [uint32](/uint32 "wikilink") [domain
unit](/domain_unit "wikilink") with two subitems: *first_rel* and
*second_rel*.

These subitems indicate which point is located in which polygon, as a
point can be located in multiple polygons and a polygon can container
multiple points, this is an *n* to *n* relation.

The *first_rel item* contains the [index
numbers](/index_number "wikilink") of the *point_data_item*.

The *second_rel item* contains the [index
numbers](/index_number "wikilink") of the *polygon_data_item*.

## applies to

-   a [data item](/data_item "wikilink") *point_data_item* with Point
    [value type](/value_type "wikilink")
-   a [data item](/data_item "wikilink") *polygon_data_item* with
    [composition](/composition "wikilink") type polygon and Point [value
    type](/value_type "wikilink")

## since version

8.035

## example

[`unit`](/unit "wikilink")<uint32>` district_relations := `**`point_in_all_polygons`**`(Pointdomain/point, district/geometry);`

|               |                |
|---------------|----------------|
| **first_rel** | **second_rel** |
| **0**         | **0**          |
| **1**         | **1**          |
| **2**         | **0**          |
| **2**         | **1**          |

|                |                   |                   |
|----------------|-------------------|-------------------|
| Pointdomain/id | Pointdomain/label | Pointdomain/point |
| 0              | A                 | {401331, 115135}  |
| 1              | B                 | {399476, 111803}  |
| 2              | C                 | {399289, 114903}  |
|                |                   |                   |

*domain Pointdomain, nr of rows = 3*

|             |                                                                 |
|-------------|-----------------------------------------------------------------|
| District/id | District/geometry                                               |
| 0           | <span style="font-style: normal">{21:{403025, 113810},{4</span> |
| 1           | <span style="font-style: normal">{17:{400990, 113269},{4</span> |
|             |                                                                 |

*domain District, nr of rows = 2*

## see also

-   [point_in_polygon](/point_in_polygon "wikilink")
-   [point_in_ranked_polygon](/point_in_ranked_polygon "wikilink")