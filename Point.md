---
title: Point
permalink: /Point/
---

## concept

-   point [data items](/data_item "wikilink") are [data
    items](/data_item "wikilink") with a two-dimensional [value
    type](/value_type "wikilink") (PointGroup) and a **single**
    coordinate for each entry.
-   [point()](/point() "wikilink") is a function creating point [data
    items](/data_item "wikilink").

The next topics on this page describe the point [data
item](/data_item "wikilink"). The point function is described on the
[point()](/point() "wikilink") page.

In the [GeoDMS](/GeoDMS "wikilink") point [data
items](/data_item "wikilink") are used for:

## vector data

The [feature attribute](/feature_attribute "wikilink") of point [vector
data](/vector_data "wikilink") always refers to **one** coordinate for
each element in the [domain](/domain_unit "wikilink").

[Vector data](/Vector_data "wikilink") if often read from a
[shape](/ESRI_Shapefile "wikilink") file, but x and y
[attributes](/attribute "wikilink") can also easily be read as numeric
[attributes](/attribute "wikilink") from other data sources and combined
with a [point function](/Point() "wikilink") to a [feature
attribute](/feature_attribute "wikilink"), as in the next example.

`unit`<uint32>` residence`
`:   `[`StorageName`](/StorageName "wikilink")` = "=System/DbName"`
`,   `[`SqlString`](/SqlString "wikilink")`   = "SELECT * FROM Residences ORDER BY id"`
`{`
`   `[`attribute`](/attribute "wikilink")<coord_rd>` x;`
`   `[`attribute`](/attribute "wikilink")<coord_rd>` y;`
`   `[`attribute`](/attribute "wikilink")<point_rd>` `[`geometry`](/geometry "wikilink")` := point(x, y, point_rd);`
`}`

The x and y [attributes](/attribute "wikilink") are read from the data
source with as [values unit](/values_unit "wikilink") coord_rd. The
geometry [data item](/data_item "wikilink") combines both x and y
coordinate with the [point function](/Point() "wikilink") to create a
two dimensional [data item](/data_item "wikilink") of coordinates. The
[values unit](/values_unit "wikilink") of this
[geometry](/geometry "wikilink") [attribute](/attribute "wikilink") is
point_rd, defining the coordinate system.

Subitems of the location item can be configured to define multiple
[visualisation styles](/Visualisation_Style "wikilink").

## grid data

As the nature of [Grid data](/Grid_data "wikilink") is two-dimensional,
the identification of a grid cell in a Grid Domain is also
two-dimensional.