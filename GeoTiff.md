---
title: GeoTiff
permalink: /GeoTiff/
---

The [(Geo)Tiff](https://en.wikipedia.org/wiki/GeoTIFF) format is our
advised format for [grid data](/Grid_Data "wikilink"), as it:

-   is open, widely used, binary(fast) and supports multiple compression
    types.
-   allows geo-referencing projection information to be embedded with
    (in an accompanying .tfw world file in the same folder) or within
    the GeoTiff file.

To read GeoTiff files we advice to use the gdal.grid storage manager,
except for uint2, uint4 and boolean data. To read data for these [value
types](/Value_Type "wikilink") or to write data (of any numeric or
boolean [value type](/value_type "wikilink")) to GeoTiff files, use the
[GeoDMS](/GeoDMS "wikilink") specific Tiff StorageManager.

Examples for reading [AHN data](https://www.ahn.nl) from the file
26az2.tiff :

## Gdal.grid StorageManager

[`unit`](/unit "wikilink")<spoint>` AHNTile`
`:   `[`StorageName`](/StorageName "wikilink")` = "%SourceDataDir%/AHN/26az2.tif" `
`,   `[`StorageType`](/StorageType "wikilink")` = "gdal.grid" `
`,   `[`DialogData`](/DialogData "wikilink")`  = "Geografie/rdc" `
`{    `
`   `[`attribute`](/attribute "wikilink")<float32>` GridData;    `
`   `[`attribute`](/attribute "wikilink")<float32>` ReadData (subdomain); `
`}`
`   `

## Tiff StorageManager

[`unit`](/unit "wikilink")<spoint>` AHNTile`
`:   `[`StorageName`](/StorageName "wikilink")` = "%SourceDataDir%/AHN/26az2.tif" `
`,   `[`DialogData`](/DialogData "wikilink")`  = "Geografie/rdc" `
`{`
`   `[`attribute`](/attribute "wikilink")<float32>` GridData;`
`   `[`attribute`](/attribute "wikilink")<float32>` ReadData (subdomain); `
`}`

See [StorageManager](/StorageManager "wikilink") for a description of
the [StorageName](/StorageName "wikilink") and
[StorageType](/StorageType "wikilink") properties.The DialogData
property needs to refer to the [unit for the coordinate
system](/How_to_configure_a_coordinate_system "wikilink") (RD, LatLong
etc) to inform the [GeoDMS](/GeoDMS "wikilink") on how to relate the
[projection](/projection "wikilink") information from the GeoTiff to the
base coordinate system of the configuration.

The geographic grid domain AHNTile is implicity defined by the
projection information and the number of rows/columns of the GeoTiff
and/or accompanying .tfw world file. The GridData
[attribute](/attribute "wikilink") has this AHNTile as [domain
unit](/domain_unit "wikilink") and is read for the whole grid.

The ReadData [attribute](/attribute "wikilink") is read for another
[domain unit](/domain_unit "wikilink"), in the example subdomain. This
geographic [domain unit](/domain_unit "wikilink") needs to be configured
and can be used to read for example the AHN data for a building or the
land use for a country from a European land use file. If only a (small)
selection of a GeoTiff file is needed, using such a ReadData
[attribute](/attribute "wikilink") as it is much faster than reading the
GridData and making the selection afterwards.

## tiles

Grids can be split up in tiles. The following example shows how a grid
is split up in a Tiled Domain with tiles of 1024 \* 1024 grid cells.

`unit`<spoint>` AHNTile`
`:   `[`StorageName`](/StorageName "wikilink")` = "%SourceDataDir%/AHN/26az2.tif" `
`,   `[`StorageType`](/StorageType "wikilink")` = "gdal.grid" `
`,   `[`DialogData`](/DialogData "wikilink")`  = "Geografie/rdc" `
`{   `
`   `[`unit`](/unit "wikilink")<wpoint>`       AHNSubTile := TileUnit(point(1024w,1024w,AHNTile); `
`   `[`attribute`](/attribute "wikilink")<float32>` ReadData (AHNSubTile); `
`}`

The ReadData [attribute](/attribute "wikilink") reads the data of the
whole grid file for the TiledDomain: AHNSubTile.

## TrueColor

In this variant GeoTiff files contain a color value (rgb code) for each
grid cell. The [GeoDMS](/GeoDMS "wikilink") supports TrueColor
Bitmap/Tiff images with 24 bits per pixel (1 byte for red, green and
blue values). The [value type](/value_type "wikilink") for the grid data
values in the [GeoDMS](/GeoDMS "wikilink") needs to be: uint32.

Example:

[`unit`](/unit "wikilink")<spoint>` referentie_tiff`
`:   `[`StorageName`](/StorageName "wikilink")` = "%projDir%/data/tif/kaart.tif"`
`,   `[`DialogData`](/DialogData "wikilink")`  = "Geography/point_rd"`
`{`
`   `[`attribute`](/attribute "wikilink")<uint32>` GridData: DialogType ="BrushColor";`
`}`

The property DialogType = "BrushColor" is configured to inform the
[GeoDMS](/GeoDMS "wikilink") the grid values are interpreted as colors
and can be used directly to visualise grid cells in the map view.

## palette based

In this variant GeoTiff files contain an index number for each grid
cell. These index numbers are related to colors in a palette. The
palette is also stored in the GeoTiff file. Based on the number of
entries in the palette (related to the number of different colors in the
file), the griddata of a palette based GeoTiff is usually configured
with value type uint4 (for 16 colors) or uint8 (for a maximum of 255
colors).

Example:

[`unit`](/unit "wikilink")<uint4>` colorindex;`
`{`
`   `[`attribute`](/attribute "wikilink")<uint32>` palette := Grid/PaletteData`
`  ,  `[`DialogType`](/DialogType "wikilink")` = "BrushColor";`
`}`
[`unit`](/unit "wikilink")<spoint>` referentie_tiff`
`:   `[`StorageName`](/StorageName "wikilink")` = "%projdir%/data/tiff_pa.tif"`
`,   `[`DialogData`](/DialogData "wikilink")`  = "Geography/point_rd"                    `
`{`
`   `[`attribute`](/attribute "wikilink")<colorindex>`  GridData;`
`   `[`attribute`](/attribute "wikilink")<units/color>` PaletteData (colorindex);`
`}`

The subitem named GridData refers to the index numbers. The subitem
named PaletteData is an [attribute](/attribute "wikilink") with a
[domain](/domain_unit "wikilink") that is unifiable with the values unit
of the GridData attribute. The PaletteData is also read from or written
to the Tiff file.

The property DialogType = "BrushColor" is configured for the palette
subitem of the palette domain to inform the [GeoDMS](/GeoDMS "wikilink")
that the palette values are to be interpreted as colors when visualizing
the grid cells in a map view.

Other palettes (not directly read from the Tiff file) can also be used,
e.g. defined explicitly in the [GeoDMS](/GeoDMS "wikilink")
configuration.

## aggregations

Aggregations can be made from the GeoTiff file by using the
[SqlString](/SqlString "wikilink") property.

If a SqlString = "number" is configured, a relation is made (if
possible) between the grid data domain and the result domain based on
the configured projection. This relation is used to count the number of
occurrences of the configured class number in the original Tiff file for
the new desired grid cell.