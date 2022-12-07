---
title: Dissolve (merge geometries)
permalink: /Dissolve_(merge_geometries)/
---

*[Configuration examples](/Configuration_examples "wikilink") Dissolve*

## introduction

Dissolving is the process of merging detailed
[polygon](/polygon "wikilink") geometries in larger
[polygon](/polygon "wikilink") geometries by removing interior segments.

In the [GeoDMS](/GeoDMS "wikilink") this can also be done based on a
[relational attribute](/relation "wikilink"), to make polygons for each
entry of the [domain](/domain_unit "wikilink") of this [relational
attribute](/relation "wikilink").

## example

[`container`](/container "wikilink")` dissolve`
`{`
`   `[`unit`](/unit "wikilink")<float32>` meter    := baseunit('meter', float32);`
`   `[`unit`](/unit "wikilink")<fpoint>`  point_rd_base;`
`   `[`unit`](/unit "wikilink")<fpoint>`  point_rd := range(point_rd_base, point(300000[meter],0[meter]), point(625000[meter],280000[meter]));`

`   `[`unit`](/unit "wikilink")<uint32>` municipality`
`   : `[`StorageName`](/StorageName "wikilink")`     = "%SourceDataDir%/CBS/2017/gem_2017.shp"`
`   , `[`StorageType`](/StorageType "wikilink")`     = "gdal.vect"`
`   , `[`StorageReadOnly`](/StorageReadOnly "wikilink")` = "True"`
`  {`
`      `[`attribute`](/attribute "wikilink")<point_rd>` geometry (polygon);`
`      `[`attribute`](/attribute "wikilink")<string>`   name;`
`      `[`attribute`](/attribute "wikilink")<string>`   regionname; `
`      `[`attribute`](/attribute "wikilink")<region>`   region_rel := rlookup(regionname, region /values);`
`   }`
`   `[`unit`](/unit "wikilink")<uint32>` region := unique(municipality/regionname)`
`   {`
`      `**[`attribute`](/attribute "wikilink")<point_rd>` ``geometry`` ``(polygon)`` ``:=`` ``partitioned_union_polygon(ipolygon(municipality/geometry),`` ``municipality/region_rel)[point_rd];`**
`   }`
`}`

## explanation

The example presents two [domains](/domain_unit "wikilink") municipality
and region. A [relation](/relation "wikilink") is configured
(region_rel) relating the municipality [domain](/domain_unit "wikilink")
to the region [domain](/domain_unit "wikilink").

The actual dissolving is done in the bold line. The
[partitioned_union_polygon](/Partitioned_union_polygon_(dissolve_by_attribute) "wikilink")
is used to dissolve the geometries of a municipality for a region. The
[ipolygon](/ipolygon "wikilink") conversion function is used as these
vector functions only work on integer coordinates. The casting back to
*\[point_rd\]* at the end of the [expression](/expression "wikilink") is
used to convert the integer coordinates back to the point_rd [values
unit](/values_unit "wikilink").