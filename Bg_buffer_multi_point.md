---
title: Bg buffer multi point
permalink: /Bg_buffer_multi_point/
---

*[Geometric functions](/Geometric_functions "wikilink")
bg_buffer_multi_point*

[left](/File:Bg_buffer_multi_point.png "wikilink")

## syntax

-   bg_buffer_multi_point(*arc/polygon_data_item*, *size*, *nr_angles*)

## definition

bg_buffer_multi_point(*arc/polygon_data_item*, *size*, *nr_angles*)
results in a multi [polygon](/polygon "wikilink") [data
item](/data_item "wikilink") with buffer circles around each coordinate
in the *arc/polygon_data_item*. The resulting [data
item](/data_item "wikilink") has the same [domain
unit](/domain_unit "wikilink") as the *arc/polygon_data_item*.

The *size* arguments indicates the buffer circle size.

The *nr_angles* arguments indicates how many angles are used to make the
buffer circles. More angles results in smoother circles but also in more
data.

The *bg_* prefix of the function name indicates that the implementation
of operator uses [boost
geometry](https://www.boost.org/doc/libs/1_80_0/libs/geometry/doc/html/index.html)
library, more specifically, the
[buffer](https://www.boost.org/doc/libs/1_80_0/libs/geometry/doc/html/geometry/reference/algorithms/buffer/buffer_4.html)
function.

## applies to

-   [attribute](/attribute "wikilink") *arc/polygon_data_item* with a
    point [value type](/value_type "wikilink") and
    [composition](/composition "wikilink") type arc or polygon
-   [parameter](/parameter "wikilink") *size* with a
    [float64](/float64 "wikilink") [value type](/value_type "wikilink")
-   [parameter](/parameter "wikilink") *nr_angles* with a
    [uint8](/uint8 "wikilink") [value type](/value_type "wikilink")

## since version

7.413

## example

[`attribute`](/attribute "wikilink")<fpoint>` coordinate_buffer_circles (polygon, district) := `**`bg_buffer_multi_point`**`(district/geometry, 10.0, 16b);`

more examples of buffer functions can be found here: [Buffer
processing](/Buffer_processing_example "wikilink")

## see also

-   [bg_buffer_point](/bg_buffer_point "wikilink")
-   [bg_buffer_linestring](/bg_buffer_linestring "wikilink")
-   [bg_buffer_multi_polygon](/bg_buffer_multi_polygon "wikilink")