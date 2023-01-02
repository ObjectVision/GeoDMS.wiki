---
title: Polygon to grid
permalink: /Polygon_to_grid/
---

*[Configuration examples](/Configuration_examples "wikilink") Polygon to
grid*

## introduction

This example is used to read an [attribute](/attribute "wikilink") from
a [polygon](/polygon "wikilink")
[shapefile](/ESRI_Shapefile "wikilink"), make a
[relation](/relation "wikilink") from the polygons to a
[grid](/grid "wikilink") and calculate the
[attribute](/attribute "wikilink") for the [grid
domain](/Grid_Domain "wikilink")

## example

[`unit`](/unit "wikilink")<uint16>` earthquake`
`:  `[`StorageName`](/StorageName "wikilink")`     = "%SourceDataDir%/physics/earthquakes.shp"`
`,  `[`StorageType`](/StorageType "wikilink")`     = "gdal.vect"`
`,  `[`StorageReadOnly`](/StorageReadOnly "wikilink")` = "True"`
`{`
`   `[`attribute`](/attribute "wikilink")<LatLong>` geometry (polygon); `<span style="color:#008800">`// LatLong must be the `[`coordinate`` ``system `](/How_to_configure_a_coordinate_system "wikilink")` unit`</span>
`   `[`attribute`](/attribute "wikilink")<int32>`   zone;               `<span style="color:#008800">`// HeatOption must be an attribute in the dbf file accompanying the shp file `</span>
`}`

[`attribute`](/attribute "wikilink")<earthquake>` earthquake_rel (gtopo) := `[`poly2grid`](/poly2grid "wikilink")`(earthquake/geometry, gtopo); `<span style="color:#008800">`// gtopo must be the `[`grid`` ``domain`](/Grid_Domain "wikilink")` unit referring to the LatLong `[`coordinate`` ``system `](/How_to_configure_a_coordinate_system "wikilink")` unit `</span>
[`attribute`](/attribute "wikilink")<int32>`      zone           (gtopo) := earthquake/zone[earthquake_rel];`