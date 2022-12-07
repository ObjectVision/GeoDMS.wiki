---
title: ASCII grid
permalink: /ASCII_grid/
---

## introduction

With the ASCII grid storage manager the [GeoDMS](/GeoDMS "wikilink") can
read data from and write data to the [ASCII
grid](https://en.wikipedia.org/wiki/Esri_grid#ASCII) format. Especially
for larger grids it is not an advised format as reading and writing
ASCII data is slow (we advice to use the [GeoTiff](/GeoTiff "wikilink")
format).

## configuration

The number of rows and columns, the [projection](/projection "wikilink")
information and the no data value of an ASCII grid can be read from the
header of the file.

Example, projection information derived from header:

[`unit`](/unit "wikilink")<uint32>` GridDomain: `[`StorageName`](/StorageName "wikilink")` = "%projdir%/data/testgrid.asc"`
`{`
`   `[`attribute`](/attribute "wikilink")<uint32>` GridData;`
`}`

The subitem GridData is the attribute with the data from the ASCII grid
file.

The [grid domain](/Grid_Domain "wikilink") can also be explicitly
configured (see the [Grid Domain](/Grid_Domain "wikilink") page).
Configuration with an explicitly configured GridDomain, the
configuration of the ASCII grid file would be:

[`attribute`](/attribute "wikilink")<uint32>` GridData (GridDomain): `[`StorageName`](/StorageName "wikilink")` = "%projdir%/data/testgrid.asc";`