---
title: Grid 2 polygon example
permalink: /Grid_2_polygon_example/
---

*[Configuration examples](/Configuration_examples "wikilink") Grid 2
polygon*

## introduction

Calculating with [grid data](/grid_data "wikilink") is usually much
faster as with [vector data](/vector_data "wikilink").

If it is still useful to transform [grid data](/grid_data "wikilink")
into [polygons](/polygon "wikilink"), see the following example:

[`parameter`](/parameter "wikilink")<meter>` gridsize := 100[meter];`

[`unit`](/unit "wikilink")<spoint>` griddomain`
`:   `[`StorageName`](/StorageName "wikilink")` = "%SourceDataDir%/src_grid.tif" `
`,   `[`StorageType`](/StorageType "wikilink")` = "gdal.grid" `
`,   `[`DialogData`](/DialogData "wikilink")`  = "Geografie/rdc" `
`{`
`   `[`attribute`](/attribute "wikilink")<float32>` GridData;`
`}`

[`unit`](/unit "wikilink")<uint32>` polydomain := subset(IsDefined(griddomain/GridData)) `
`{`
`   `[`attribute`](/attribute "wikilink")<rdc>` point_rdc       := Nr_OrgEntity[rdc];`
`   `[`attribute`](/attribute "wikilink")<rdc>` geometry (poly) := points2sequence(pointset/point, pointset/sequence, pointset/ordinal);`

`   `[`unit`](/unit "wikilink")<uint32>` pointset := union_unit(.,.,.,.,.)`
`   {`
`       `[`attribute`](/attribute "wikilink")<rdc>`    point    := union_data(.`
`          , point_rdc                                         `<span style="color:#008800">`// left top `</span>
`          , point_rdc + point(gridsize, 0[meter], rdc)        `<span style="color:#008800">`// right top `</span>` `
`          , point_rdc + point(gridsize, -gridsize, rdc)       `<span style="color:#008800">`// right bottom `</span>
`          , point_rdc + point(0[meter], -gridsize, rdc)       `<span style="color:#008800">`// left bottom `</span>
`          , point_rdc                                         `<span style="color:#008800">`// left top `</span>
`       );`
`       `[`attribute`](/attribute "wikilink")`<..>     sequence := union_data(., id(..), id(..), id(..), id(..), id(..))[uint32];`
`       `[`attribute`](/attribute "wikilink")<uint32>` ordinal  := union_data(., const(0,..), const(1,..), const(2,..), const(3,..), const(4,..));`
`    }`
`}`

## explanation

This example results in a set of square [polygons](/polygon "wikilink")
for each grid cell with non missing data in the GridData
[attribute](/attribute "wikilink"). The Subset with the isDefined
functions results in a uint32 [domain unit](/domain_unit "wikilink")
with entries for each defined cell. In this subset also other criteria
can be used to make selections of the relevant set of grid cells.

The configured pointset [domain unit](/domain_unit "wikilink") has 5
times the number of entries of the subset [domain
unit](/domain_unit "wikilink"). This pointset domain is used to define
for each polygon the topleft, bottomleft, bottomright, topright and
again topleft coordinate. With the
[points2sequence](/points2sequence "wikilink") function these points are
converted to [polygons](/polygon "wikilink").

The square polygons can be dissolved into large polygons (interior
polygon segments are removed), by using the
[union_polygon](/Union_polygon_(dissolve) "wikilink") or
[partitioned_union_polygon](/Partitioned_union_polygon_(dissolve_by_attribute) "wikilink")
functions.