---
title: Coordinate conversions
permalink: /Coordinate_conversions/
---

## introduction

Coordinates in the [GeoDMS](/GeoDMS "wikilink") can be converted between
and within [coordinate system](/coordinate_system "wikilink")s. This can
be useful if:

-   your source data uses different coordinates as your project
-   you want to convert vector data to grids or vice versa
-   your coordinates need to be converted to integer coordinates for
    polygon operations
-   your want to [simplify your
    geometry](https://strk.kbt.io/blog/2012/04/13/simplifying-a-map-layer-using-postgis-topology/)

## between different coordinate systems

To convert [vector data](/vector_data "wikilink") between different
[coordinate system](/coordinate_system "wikilink")s, [geometric
functions](/geometric_functions "wikilink") are available to convert
e.g.
[Rijksdriehoekcoördinaten](https://nl.wikipedia.org/wiki/Rijksdriehoeksco%C3%B6rdinaten)
to LatLongWgs84 coordinates. You can also define your own conversion
from one coordinate system to another using EPSG codes:

[`unit`](/unit "wikilink")<upoint>` rdc_base   : format = "EPSG:28992";`
[`unit`](/unit "wikilink")<dpoint>` wgs84_base : format = "EPSG:4326";`
[`parameter`](/parameter "wikilink")<rdc_base>`   rdc_point   := `[`point`](/point "wikilink")`(390390, 111612, rdc_base);`
[`parameter`](/parameter "wikilink")<wgs84_base>` wgs84_point := `[`convert`](/convert "wikilink")`(rdc_point, wgs84_base);`

## vector data to grid and vice versa

See [Point 2 Grid](/Point_2_Grid "wikilink") and [Grid 2
Point](/Grid_2_Point "wikilink") examples for how to convert [vector
data](/vector_data "wikilink") and [grid data](/Grid_Data "wikilink")

## conversions within a coordinate system

conversions within a coordinate system, for instance to integer
coordinates or from meter to hectometer can be configured in two steps:

1\) configure the new [values unit](/values_unit "wikilink") with an
[expression](/expression "wikilink") relating to the original [values
unit](/values_unit "wikilink")

2\) relate the coordinates with the [value](/value "wikilink") function

See the following example:

[`unit`](/unit "wikilink")<float32>` m               := baseunit('m', float32), label = "meter";`
[`unit`](/unit "wikilink")<fpoint>`  point_rd_base   : format = "EPSG:28992";`
[`unit`](/unit "wikilink")<fpoint>`  point_rd        := range(point_rd_base, point(300000[m],0[m]), point(625000[m],280000[m]));`
[`unit`](/unit "wikilink")<ipoint>`  point_rd_ipoint := ipoint(point_rd);`
[`unit`](/unit "wikilink")<ipoint>`  point_rd_hectom := `<span style="color:#008800">`//values unit for rijkdsriehoekcoordinates in hectometers`</span>
`  gridset(`
`   point_rd`
`  ,point(100f,100f,point_rd)`
`  ,point(0f  ,  0f,point_rd)`
`  ,ipoint`
`);         `

[`attribute`](/attribute "wikilink")<point_rd>`        geometry        (`[`domain`](/DomainUnit "wikilink")`, polygon);`
[`attribute`](/attribute "wikilink")<point_rd_ipoint>` geometry_ipoint (`[`domain`](/DomainUnit "wikilink")`, polygon) := geometry[point_rd_ipoint];`
[`attribute`](/attribute "wikilink")<point_rd_hectom>` geometry_hectom (`[`domain`](/DomainUnit "wikilink")`, polygon) := geometry[point_rd_hectom];`

The point_rd_ipoint && point_rd_hectom [values
units](/values_unit "wikilink") are configured based on the [base unit
of this coordinate
system](/How_to_configure_a_coordinate_system "wikilink"): point_rd (in
meters).

The geometry_ipoint [attribute](/attribute "wikilink") results in an
integer variant of the geometry coordinates. The geometry_hectom
[attribute](/attribute "wikilink") results in coordinates in hectometer.

## conversion issues

For [polygon data](/Polygon "wikilink"), converting coordinates might
result in unexpected lines in the visualisation, see the next example:

[<File:ConvertCoordinatesIssue.png>](/File:ConvertCoordinatesIssue.png "wikilink")

This is related to the [polygon](/polygon "wikilink") data model, using
artificial lines between rings. This issue can be solved by [cleaning
the polygon geometry](/clean_polygon_geometry "wikilink").

## see also

-   [coordinate system](/coordinate_system "wikilink")