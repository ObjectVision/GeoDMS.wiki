---
title: Arc Info Binary Grid
permalink: /Arc_Info_Binary_Grid/
---

[Arc Info Binary Grid](https://en.wikipedia.org/wiki/Esri_grid) Files
can be read with the GDAL [StorageManager](/StorageManager "wikilink").

## example

[`unit`](/unit "wikilink")<wpoint>` aig`
`:   `[`StorageName`](/StorageName "wikilink")` = "%sourcedatadir%/aigrid_test"`
`,   `[`StorageType`](/StorageType "wikilink")` = "gdal.grid"`
`,   `[`DialogData`](/DialogData "wikilink")`  = "Geography/WorldBaseUnit"`
`{`
`  `[`unit`](/unit "wikilink")<wpoint>` World1kmGrid := `
`      TiledUnit(`
`         point(uint16(1024), uint16(1024),aig)`
`      );`
`   `[`attribute`](/attribute "wikilink")<uint8>` ReadData (World1kmGrid);`
`}`

The [StorageName](/StorageName "wikilink") property refers to the folder
with the grid data. The [projection](/projection "wikilink") information
is also read from this folder.

The [DialogData](/DialogData "wikilink") property needs to refer to the
base unit for the coordinate system to inform the
[GeoDMS](/GeoDMS "wikilink") on how to relate the
[projection](/projection "wikilink") information from the grid file to
the [coordinate system of the
configuration](/How_to_configure_a_coordinate_system "wikilink"), in
this case WorldBaseUnit.

The configured World1kmGrid is a [tiled unit](/TiledUnit "wikilink").
This [unit](/unit "wikilink") is used to read the data from the binary
grid file in [tiles](/tile "wikilink") of 1024\*1024 grid cells.