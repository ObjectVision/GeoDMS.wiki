---
title: Grid Data
permalink: /Grid_Data/
---

Attributes of [grid domains](/Grid_Domain "wikilink") are usually stored
in source files with [grid data](/Grid_data "wikilink") formats and read
from and/or written to with [grid
StorageManager](/Grid_data "wikilink"), see the next example:

[`container`](/container "wikilink")` Nuts2`
`:  `[`StorageName`](/StorageName "wikilink")`     = "%sourceDataDir%/EUCS_100m/nuts2_100m/Nuts2.tif"`
`,  `[`StorageReadOnly`](/StorageReadOnly "wikilink")` = "True"`
`{`
`   `[`attribute`](/attribute "wikilink")<Geography/Regions/Nuts2All>` GridData (Geography/Lamb100mGrid)`
`   `[`attribute`](/attribute "wikilink")<Geography/Regions/Nuts2All>` ReadData (domain_grid);`
`}`

The GridData [attribute](/attribute "wikilink") reads the whole
[GeoTiff](/GeoTiff "wikilink") file, the
[projection](/projection "wikilink") information is read from the
Nuts2All.tifw file. This information need to match with the configured
[projection](/projection "wikilink") of the Geography/Lambert100mGrid.

The ReadData [attribute](/attribute "wikilink") reads a selection of the
[GeoTiff](/GeoTiff "wikilink") file, based on the configured
domain_grid. If ony data for a selection is needed, use this
[attribute](/attribute "wikilink"), as it reads much faster.

Most functions in the [GeoDMS](/GeoDMS "wikilink") apply to
[attributes](/attribute "wikilink") of both one-dimensional as well as
[grid domains](/Grid_Domain "wikilink"). The [Grid
functions](/Grid_functions "wikilink") apply only to attributes of [grid
domains](/Grid_Domain "wikilink").