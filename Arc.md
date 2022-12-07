---
title: Arc
permalink: /Arc/
---

*[vector data](/vector_data "wikilink") Arc*

## introduction

Arc [feature attributes](/feature_attribute "wikilink") are
[attributes](/attribute "wikilink") with a two-dimensional [value
type](/value_type "wikilink") (PointGroup) and at least two coordinates
for each entry in the [domain unit](/domain_unit "wikilink").

Arc attributes are used as [feature
attribute](/feature_attribute "wikilink") for [vector
data](/vector_data "wikilink"). The points in the correct sequence
define an [arc](https://en.wikipedia.org/wiki/Arc_(geometry)), a line
between a start point, zero or more intermediates and an end point.

Arc attributes are often used for [geographic](/geography "wikilink")
coordinates of roads, railways, rivers etc.

It is important to make the [GeoDMS](/GeoDMS "wikilink") aware that a
sequence of coordinates need to be interpreted as an arc, this is done
by configuring the [composition type](/Composition "wikilink") to arc.

## example

The following example shows the configuration of a [domain
unit](/domain_unit "wikilink") road, in which each road is represented
by one arc.

[`unit`](/unit "wikilink")<uint32>` road: `[`StorageName`](/StorageName "wikilink")` = "%SourceDataDir%/OSM/road.dbf"`
`{`
`   `[`attribute`](/attribute "wikilink")<point_rd>` `[`geometry`](/geometry "wikilink")` (arc): `[`StorageName`](/StorageName "wikilink")` = "%SourceDataDir%/OSM/road.shp";`
`   `[`attribute`](/attribute "wikilink")<string>`   name;`
`}`