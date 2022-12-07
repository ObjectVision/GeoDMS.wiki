---
title: Split polygon
permalink: /Split_polygon/
---

*[Geometric functions](/Geometric_functions "wikilink") split_polygon*

[left](/File:Split_w320.png "wikilink")

## syntax

-   split_polygon(*polygon_data_item*)

## description

split_polygon(polygon_data_item) results in a new uint32 [domain
unit](/domain_unit "wikilink") with **single polygons** for each
(multi)[polygon](/polygon "wikilink") in the *polygon_data_item*
[argument](/argument "wikilink").

If the original *polygon_data_item* only contains single polygons, the
resulting [domain unit](/domain_unit "wikilink") has the same number of
elements as the [domain](/domain_unit "wikilink") of the
*polygon_data_item* [argument](/argument "wikilink").

The figure illustrates a source *polygon_data_item* (left image) of a
[domain](/domain_unit "wikilink") with four entries.

Each color represents an entry in the *polygon_data_item*, the red and
green areas are multipolygons.

The resulting [domain](/domain_unit "wikilink") of the split_polygon
function for this *polygon_data_item* will contain seven entries, with a
single polygon for each entry (right image).

The split_polygon functions generates two subitems:

-   [geometry](/geometry "wikilink"): the
    [geometry](/geometry "wikilink") of the single
    [polygons](/polygon "wikilink"). This
    [attribute](/attribute "wikilink") has the same [values
    unit](/values_unit "wikilink") as the *polygon_data_item*
    [argument](/argument "wikilink").
-   nr_OrgEntity: a [relation](/relation "wikilink") for the new domain
    towards the domain of the *polygon_data_item* argument.

## applies to

[attribute](/attribute "wikilink") *polygon_data_item* with an ipoint or
spoint [value type](/value_type "wikilink")

## conditions

1.  The [composition](/composition "wikilink") type of the
    *polygon_data_item* [argument](/argument "wikilink") needs to be
    polygon.
2.  The [domain unit](/domain_unit "wikilink") of the polygon_data_item
    [argument](/argument "wikilink") must be of [value
    type](/value_type "wikilink") uint32

This function results in problems for (integer) coordinates larger than
2^25 (after translation where the first point is moved to (0, 0)). If
your integer coordinates for instance represent mm, 2^25\[mm\] = about
33 \[km\]. The reason is that for calculating intersections, products of
coordinates are calculated and casted to float64 with a 53 bits mantissa
(in the development/test environment of boost::polygon these were
float80 values with a 64 bits mantissa). We advise to keep the size of
your integer coordinates for polygons limited and for instance do not
use a mm precision for country borders (meter or kilometer might be
sufficient).

## since version

7.042

## example

`unit`<uint32>` single_polygons := `**`split_polygon`**`(multipolygon/geometry);`

## see also

-   [union_polygon](/Union_polygon_(dissolve) "wikilink") (dissolve)