---
title: XY order
permalink: /XY_order/
---

## default

By default the orientation in [point
functions](/Geometric_functions "wikilink") in the
[GeoDMS](/GeoDMS "wikilink") is Y, X (column/row). This originates from
the fact that the [GeoDMS](/GeoDMS "wikilink") was developed to
calculate mainly with [grid data](/Grid "wikilink"), in which the
orientation is usually colum/row.

## setting

Later on, when the [GeoDMS](/GeoDMS "wikilink") was used more and more
for projects using also (and mainly) [vector
data](/vector_data "wikilink"), a setting was introduced in the
[config.ini](/config.ini "wikilink") to set the orientation (Y,X or
X,Y).

**YX** : For projects with mainly [grid data](/Grid "wikilink") we
advice to keep the default orientation Y, X. No settings has to be added
to the [config.ini](/config.ini "wikilink") or the following setting can
be added:

`ConfigPointColRow=0`

**XY** : For projects with mainly [vector data](/vector_data "wikilink")
we advice to overrule the order to X, Y by the following setting in the
[config.ini](/config.ini "wikilink") file:

`ConfigPointColRow=1`

## examples

The following two examples show how to configure a geographic [Grid
Domain](/Grid_Domain "wikilink"), based on the setting for the X,Y
order:

**I** (default order of **Y,X**):

[`unit`](/unit "wikilink")<fpoint>` rdc_meter: Range = "[{300000, 0}, {625000, 280000})"; `

[`parameter`](/parameter "wikilink")<rdc_meter>` TopLeftCoord := point(float32(625000), float32(10000), rdc_meter);`

[`parameter`](/parameter "wikilink")<int16>` nrofrows := int16(3250);`
[`parameter`](/parameter "wikilink")<int16>` nrofcols := int16(2700);`

[`unit`](/unit "wikilink")<spoint>` rdc_100m`
`:=  range(`
`      gridset(`
`         rdc_meter`
`        ,point(float32(-100), float32(100), rdc_meter)`
`        ,TopLeftCoord`
`        ,spoint`
`      )`
`      ,point(int16(0), int16(0))`
`      ,point(nrofrows, nrofcols)`
`   )`
`,  Descr = "rdCoords/100m van NW naar SE (3250 rows, 2700 cols)";`

**II** (order overruled to **X, Y**):

[`unit`](/unit "wikilink")<fpoint>` rdc_meter: Range = "[{0, 300000}, {280000, 625000})";`

[`parameter`](/parameter "wikilink")<rdc_meter>` TopLeftCoord := point(float32(10000), float32(625000), rdc_meter);`

[`parameter`](/parameter "wikilink")<int16>` nrofrows := int16(3250);`
[`parameter`](/parameter "wikilink")<int16>` nrofcols  := int16(2700);`

[`unit`](/unit "wikilink")<spoint>` rdc_100m`
` :=  range(`
`       gridset(`
`          rdc_meter`
`         ,point(float32(100), float32(-100), rdc_meter)`
`         ,TopLeftCoord`
`         ,spoint`
`       )`
`       ,point(int16(0), int16(0))`
`       ,point(nrofcols, nrofrows)`
`   )`
`,  Descr = "rdCoords/100m van NW naar SE (3250 rows, 2700 cols)";`