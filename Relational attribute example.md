---
title: Relational attribute example
permalink: /Relational_attribute_example/
---

*[Configuration examples](/Configuration_examples "wikilink"):
Relational attribute*

## introduction

[Relational attributes](/relation "wikilink") are used to relate
[domains](/domain_unit "wikilink"). They are use in many calculations,
especially in [aggregation](/aggregation_functions "wikilink") and
[relational functions](/relational_functions "wikilink").

Relational attributes can be made in different ways, two examples that
occur often are presented here

## example 1, relation based on (external) code attributes

[`container`](/container "wikilink")` administrative`
`{`
`   `[`unit`](/unit "wikilink")<uint32>` neighborhood`
`   :  `[`StorageName`](/StorageName "wikilink")` = "%SourceDataDir%/CBS/2017/neighborhood"`
`   ,  `[`StorageType`](/StorageType "wikilink")` = "gdal.vect"`
`  {`
`     `[`attribute`](/attribute "wikilink")<string>`       municipality_code;`
`     `[`attribute`](/attribute "wikilink")<municipality>` `**`municipality_rel`**` := rlookup(municipality_code, municipality/values);`
`  }`
`  `[`unit`](/unit "wikilink")<uint32>` municipality := unique(neighborhood/municipality_code);`
`}`

*Explanation:*

The example presents how an external code can be used to configure a
[relation](/relation "wikilink"). In the example the external code
municipality_code is read from a [storage](/source "wikilink"). Based on
this [attribute](/attribute "wikilink") the municipality [domain
unit](/domain_unit "wikilink") is configured with the
[unique](/unique "wikilink") function. This results in a [domain
unit](/domain_unit "wikilink") with the generated
[subitem](/subitem "wikilink") values, containing all unique
municipality_codes in alphabetic order.

The resulting [relation](/relation "wikilink"): **municipality_rel**
[attribute](/attribute "wikilink"), configured with the
[rlookup](/rlookup "wikilink") values, results in the [index
numbers](/index_numbers "wikilink") of the municipality
[domain](/domain_unit "wikilink") for the neighborhood
[domain](/domain_unit "wikilink").

## example 2, relation based on geometry (point in polygon)

[`container`](/container "wikilink")` bag`
`{`
`   `[`unit`](/unit "wikilink")<uint32>` vbo`
`   :  `[`StorageName`](/StorageName "wikilink")`  = "%SourceDataDir%/BAG/20170101/vbo.shp"`
`   ,  `[`StorageType`](/StorageType "wikilink")`  = "gdal.vect"`
`  {`
`     `[`attribute`](/attribute "wikilink")<point_rd>`     geometry;`
`     `[`attribute`](/attribute "wikilink")<municipality>` `**`municipality_rel`**` := point_in_polygon(geometry, municipality/geometry);`
`  }`
`  `[`unit`](/unit "wikilink")<uint32>` municipality`
`   :  `[`StorageName`](/StorageName "wikilink")` = "%SourceDataDir%/CSB/2017/municipality.shp"`
`   ,  `[`StorageType`](/StorageType "wikilink")` = "gdal.vect"`
`  {`
`     `[`attribute`](/attribute "wikilink")<point_rd>` geometry (poly);`
`  }`
`}`

*Explanation:*

The example presents how a [relation](/relation "wikilink") can be
configured based on a point in polygon relation. In the example the
geometry of a vbo (verblijfsobject in the [BAG](/BAG "wikilink")) and
the geometry of municipalities are read from
[storages](/source "wikilink"). The
[point_in_polygon](/point_in_polygon "wikilink") function results in the
[index numbers](/index_numbers "wikilink") of the municipality
[domain](/domain_unit "wikilink") for the vbo
[domain](/domain_unit "wikilink"). The relation indicates in which
municipality the vbo is located.