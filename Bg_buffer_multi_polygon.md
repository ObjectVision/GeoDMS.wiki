---
title: Bg buffer multi polygon
permalink: /Bg_buffer_multi_polygon/
---

*[Geometric functions](/Geometric_functions "wikilink")
bg_buffer_multi_polygon*

[left](/File:Bg_buffer_multi_polygon.png "wikilink")

## syntax

-   bg_buffer_multi_polygon(*polygon_data_item*, *size*, *nr_angles*)

## definition

bg_buffer_multi_polygon(*point_data_item*, *size*, *nr_angles*) results
in a [polygon](/polygon "wikilink") [data item](/data_item "wikilink")
with buffer polygons around each polygon in the *polygon_data_item*. The
resulting [data item](/data_item "wikilink") has the same [domain
unit](/domain_unit "wikilink") as the *polygon_data_item*.

The *size* arguments indicates the buffer size.

The *nr_angles* arguments indicates how many angles are used to make the
buffer angles. More angles results in smoother circles but also in more
data.

The *bg_* prefix of the function name indicates that the implementation
of operator uses [boost
geometry](https://www.boost.org/doc/libs/1_80_0/libs/geometry/doc/html/index.html)
library, more specifically, the
[buffer](https://www.boost.org/doc/libs/1_80_0/libs/geometry/doc/html/geometry/reference/algorithms/buffer/buffer_4.html)
function.

## description

The bg_buffer_multi_polygon function can be used as alternative for the
[polygon_inflated](/polygon_inflated "wikilink") and
[polygon_deflated](/polygon_deflated "wikilink") functions. The
bg_buffer_multi_polygon is much faster, but for complex polygons it
might be less accurate.

-   Use a positive *size* argument to increase polygons (outer rings
    including islands are increased, inner rings (lakes) are decreased).
-   Use a negative *size* argument to decrease polygons (outer rings
    including islands are decreased, inner rings (lakes) are increased).

If only the buffer polygon without the orginal polygon is needed, use
the [sub (difference)](/sub_(difference) "wikilink") function the cutout
the original polygon from the result of the bg_buffer_multi_polygon
function.

The bg_buffer_multi_polygon does not always work correctly with holes
and lakes if polygon geometries are not valid. If self-interactions
occur in polygons we noticed unexpected results. We advice to use e.g.
QGis to check the validity of your polygons before applying the
bg_buffer_multi_polygon function. Within the
[GeoDMS](/GeoDMS "wikilink") you can use the [mul
(overlap)](/mul_(overlap) "wikilink") function (first and second
argument are the same) to clean your polygon topology. In our test cases
this solved the issue.

## applies to

-   [attribute](/attribute "wikilink") *polygon_data_item* with a point
    [value type](/value_type "wikilink") and a [composition
    type](/composition_type "wikilink") polygon.
-   [parameter](/parameter "wikilink") *size* with a
    [float64](/float64 "wikilink") [value type](/value_type "wikilink")
-   [parameter](/parameter "wikilink") *nr_angles* with a
    [uint8](/uint8 "wikilink") [value type](/value_type "wikilink")

## since version

8.031

## example

[`attribute`](/attribute "wikilink")<fpoint>` polygon_buffer (arcset) := `**`bg_buffer_multi_polygon`**`(polyset/geometry, 10.0, 16b);`

more examples of buffer functions can be found here: [Buffer
processing](/Buffer_processing_example "wikilink")

## see also

-   [bg_buffer_point](/bg_buffer_point "wikilink")
-   [bg_buffer_linestring](/bg_buffer_linestring "wikilink")
-   [bg_buffer_multi_point](/bg_buffer_multi_point "wikilink")