---
title: Bg buffer linestring
permalink: /Bg_buffer_linestring/
---

*[Geometric functions](/Geometric_functions "wikilink")
bg_buffer_linestring*

[left](/File:Bg_buffer_linestring.png "wikilink")

## syntax

-   bg_buffer_linestring(*arc_data_item*, *size*, *nr_angles*)

## definition

bg_buffer_linestring(*point_data_item*, *size*, *nr_angles*) results in
a [polygon](/polygon "wikilink") [data item](/data_item "wikilink") with
buffer polygons around each arc in the *arc_data_item*. The resulting
[data item](/data_item "wikilink") has the same [domain
unit](/domain_unit "wikilink") as the *arc_data_item*, with
[composition](/composition "wikilink") type poly.

The *size* argument indicates the buffer size.

The *nr_angles* argument indicates how many angles are used to make the
buffer angles. More angles results in smoother circles but also in more
data.

The *bg_* prefix of the function name indicates that the implementation
of operator uses [boost
geometry](https://www.boost.org/doc/libs/1_80_0/libs/geometry/doc/html/index.html)
library, more specifically, the
[buffer](https://www.boost.org/doc/libs/1_80_0/libs/geometry/doc/html/geometry/reference/algorithms/buffer/buffer_4.html)
function.

## applies to

-   [attribute](/attribute "wikilink") *arc_data_item* with a point
    [value type](/value_type "wikilink") and a
    [composition](/composition "wikilink") type arc. Composition type
    polygon might also work but is not yet tested.
-   [parameter](/parameter "wikilink") *size* with a
    [float64](/float64 "wikilink") [value type](/value_type "wikilink")
-   [parameter](/parameter "wikilink") *nr_angles* with a
    [uint8](/uint8 "wikilink") [value type](/value_type "wikilink")

## since version

8.031

## example

[`attribute`](/attribute "wikilink")<fpoint>` arc_buffer (poly, arcset) := `**`bg_buffer_linestring`**`(arcset/geometry, 10.0, 16b);`

more examples of buffer functions can be found here: [Buffer
processing](/Buffer_processing_example "wikilink")

## see also

-   [bg_buffer_point](/bg_buffer_point "wikilink")
-   [bg_buffer_multi_polygon](/bg_buffer_multi_polygon "wikilink")
-   [bg_buffer_multi_point](/bg_buffer_multi_point "wikilink")