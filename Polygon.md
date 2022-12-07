---
title: Polygon
permalink: /Polygon/
---

*[vector data](/vector_data "wikilink") Polygon*

## introduction

Polygon [feature attributes](/feature_attribute "wikilink") are
[attributes](/attribute "wikilink") with a two-dimensional [value
type](/value_type "wikilink") (PointGroup) and at least three
coordinates for each entry in the [domain
unit](/domain_unit "wikilink").

Polygon [attributes](/attribute "wikilink") are used as [feature
attribute](/feature_attribute "wikilink") for [vector
data](/vector_data "wikilink"). The points in the correct sequence
define a [polygon](https://en.wikipedia.org/wiki/Polygon), a surface
defined between a start point, one or more intermediates and an end
point. The start point and end point need to be identical.

Polygon [attributes](/attribute "wikilink") are often used for
[geographic](/Geography "wikilink") coordinates of regions, countries
etc..

It is important to make the [GeoDMS](/GeoDMS "wikilink") aware that a
sequence of coordinates need to be interpreted as an polygon, this is
done by configuring the [composition type](/composition "wikilink") to
polygon.

## data model

In the [GeoDMS](/GeoDMS "wikilink") data model a polygon is a sequence
of points. The order of points in a sequence needs to be clockwise for
exterior bounds (islands) and counter clockwise for holes in polygons
(lakes).

For polygons with multiple rings (islands or holes), artificial lines
are added between the rings, that are ignored when mapping the data in a
mapview. But these artificial lines can effect [arc](/arc "wikilink")
oriented functions like [arc length](/arc_length "wikilink") and
[connect info](/connect_info "wikilink").

We advice to configure the [split polygon](/split_polygon "wikilink")
function first on polygons with multiple rings and apply
[arc](/arc "wikilink") oriented functions on the result of the [split
polygon](/split_polygon "wikilink").

## example

The polygon example a describes a data structure where each element in a
[domain](/domain_unit "wikilink") is related to one or multiple polygon
geometries. In these cases two [domain units](/domain_unit "wikilink")
are necessary (such a structure could also apply to
[arcs](/arc "wikilink")):

[`container`](/container "wikilink")` administrative`
`{`
`   `[`unit`](/unit "wikilink")<uint8>` province`
`   :   `[`NrofRows`](/NrofRows "wikilink")`   = 13`
`   ,   `[`DialogData`](/DialogData "wikilink")` = "ProvinceShapes/prvnr"`
`   ,   `[`DialogType`](/DialogType "wikilink")` = "Map"`
`   {`
`      `[`attribute`](/attribute "wikilink")<string>` label: ['Abroad','Groningen','Friesland','Drenthe','Overijssel','Gelderland','Utrecht','Noord-Holland','Zuid-Holland','Zeeland','Noord-Brabant','Limburg','Flevoland'];`
`   }`
`   `[`unit`](/unit "wikilink")<uint32>` ProvinceShape: `[`StorageName`](/StorageName "wikilink")` = "%projDir%/data/Geography/prv.dbf"`
`   {`
`      `[`attribute`](/attribute "wikilink")<point_rd>` `[`geometry`](/geometry "wikilink")` (polygon) : `[`StorageName`](/StorageName "wikilink")` = "%projDir%/data/Geography/prv.shp";`
`      `[`attribute`](/attribute "wikilink")<province>` prvnr;`
`   }`
`}`

The following two [domain units](/domain_unit "wikilink") are
configured:

1.  The province [unit](/unit "wikilink") is the [domain
    unit](/domain_unit "wikilink") of the administrative regions called
    provinces. The labels are configured for this [domain
    unit](/domain_unit "wikilink") as [data item](/data_item "wikilink")
    in the configuration. The [DialogType](/DialogType "wikilink") is
    set to Map and the [DialogData](/DialogData "wikilink") to the prvnr
    [relation](/relation "wikilink") referring to the ProvinceShapes
    [domain unit](/domain_unit "wikilink").
2.  The ProvinceShape [domain unit](/domain_unit "wikilink") describes
    the total set of geometries/shapes. Some provinces like Friesland
    consist of multiple shapes (multiple islands). Therefore the number
    of elements of this ProvinceShape [domain](/domain_unit "wikilink")
    is larger than the number of elements of the province
    [domain](/domain_unit "wikilink").

Each ProvinceShape element is related to one province. This relation,
called prvnr is read from the .dbf file.

The [feature attribute](/feature_attribute "wikilink")
[geometry](/geometry "wikilink") is read from the [shape
file](/ESRI_Shapefile "wikilink") and has *polygon* configured as
[composition type](/composition "wikilink").