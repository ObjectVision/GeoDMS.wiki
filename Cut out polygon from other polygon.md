---
title: Cut out polygon from other polygon
permalink: /Cut_out_polygon_from_other_polygon/
---

*[ Configuration examples](/_Configuration_examples "wikilink") Cut out
polygon from other polygon*

## introduction

The script presents an example to cut out a
[polygon](/polygon "wikilink") from another
[polygon](/polygon "wikilink").

## example

[`unit`](/unit "wikilink")<uint32>` Square : `[`nrofrows`](/NrofRows "wikilink")` = 1`
`{`
`   `<span style="color:#008800">`// create a square`</span>
`   `[`attribute`](/attribute "wikilink")<meter>` left   := const(      0,.,meter);`
`   `[`attribute`](/attribute "wikilink")<meter>` right  := const( 280000,.,meter);`
`   `[`attribute`](/attribute "wikilink")<meter>` top    := const( 625000,.,meter);`
`   `[`attribute`](/attribute "wikilink")<meter>` bottom := const( 300000,.,meter);`

`   `[`attribute`](/attribute "wikilink")<rdc_meter>` left_top     := point(   top, left,  rdc_meter);`
`   `[`attribute`](/attribute "wikilink")<rdc_meter>` right_top    := point(   top, right, rdc_meter);`
`   `[`attribute`](/attribute "wikilink")<rdc_meter>` right_bottom := point(bottom, right, rdc_meter);`
`   `[`attribute`](/attribute "wikilink")<rdc_meter>` left_bottom  := point(bottom, left,  rdc_meter);`

`   `[`unit`](/unit "wikilink")<uint32>` pointset : nrofrows = 5`
`   {`
`      attribute`<rdc_meter>` coordr := union_data(., left_top, right_top, right_bottom, left_bottom, left_top);`
`   }`

`   attribute`<rdc_meter>` geometry   (polygon) := points2sequence(pointset/coord, const(0, pointset, square), id(pointset));`
`   attribute`<ipoint>`    geometry_i (polygon) := ipolygon(geometry);`

`   `<span style="color:#008800">` // cut out polygon is for instance the boundary of the first municipality (`[`index`` ``number`](/index_numbers "wikilink")` = 0), here referred to as cut_out_polygon.`</span>` `
`  `**`attribute`<rdc_meter>` ``square_with_polygon_cut_out`` ``(poly)`` ``:=`` ``(geometry_i`` ``-`` ``cut_out_polygon/geometry_i[0])[rdc_meter];`**
`}`

## explanation

The example first configures a square [polygon](/polygon "wikilink") for
the whole of the Netherlands.

The actual cutting out is done in the bold line. The
[**-**](/Sub_(difference) "wikilink") function is used to cut out the
first geometry in the cut_out_polygon [domain](/Domain_unit "wikilink")
for instance the first municipality in the Netherlands, from the square.

The [ipolygon](/ipolygon "wikilink") conversion function is used as
these vector functions only work on integer coordinates. The casting
back to *\[rdc_meter\]* at the end of the
[expression](/expression "wikilink") is used to convert the integer
coordinates back to the rdc_meter [values
unit](/values_unit "wikilink").