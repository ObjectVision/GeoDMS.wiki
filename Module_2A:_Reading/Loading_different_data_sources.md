---
title: Module 2A: Reading Loading different data sources
permalink: /Module_2A:_Reading/Loading_different_data_sources/
---

## Non spatial data

Probably the most used non spatial data source in
[GeoDMS](/GeoDMS "wikilink") project is the .csv file.

We can use the the gdal [StorageManager](/StorageManager "wikilink") (a
software component used to read/write data from a source).

Assume we have a [csv](/csv "wikilink") file with three *attributes*:
*municipalityname*, *municipalitycode* and *nrinhabitants*. Configuring
such a file look as follows:

`unit`<uint32>` municipality `
`:   `[`StorageName`](/StorageName "wikilink")`     = "%ProjDir%/Data/municipality.csv"`
`,   `[`StorageType`](/StorageType "wikilink")`     = "gdal.vect"`
`,   `[`StorageReadOnly`](/StorageReadOnly "wikilink")` = "True"`
`{`
`    `[`attribute`](/attribute "wikilink")<nr_inh>` nr_inhabitants := nrinhabitants[nr_inh];`
`}`

The [StorageName](/StorageName "wikilink") property refers to the file
read. The [StorageType](/StorageType "wikilink") property informs the
[GeoDMS](/GeoDMS "wikilink") we will use the gdal.vect (part of
[GDAL](https://gdal.org)) [StorageManager](/StorageManager "wikilink").

With the [StorageReadOnly](/StorageReadOnly "wikilink") property is
configured that the data is meant to be read only, so only as a source
to read data from.

By default all *[attributes](/Attribute "wikilink")* are read from the
.csv file with [string](/string "wikilink") as [values
unit](/values_unit "wikilink"). For *municipalityname* and
*municipalitycode* this is fine.

For *nrinhabitants* a numeric [values unit](/values_unit "wikilink")
with [metric](/metric "wikilink") is preferred, so we configure
explicitly nr_inhabitants with as [values unit](/values_unit "wikilink")
nr_inh.

Other non spatial data is read from other table formats like:
[dbf](/dbf "wikilink"), [xdb,](/Xdb_StorageManager "wikilink")
[xml](/xml "wikilink") or databases as [MsAccess](/MsAccess "wikilink").

## Spatial data

Spatial data is also read from files/databases. For spatial data an
important distinction is made between:

-   [Vector data](/Vector_data "wikilink")
-   [Grid Data](/Grid_Data "wikilink")

## Vector data

The essence of vector data is that it always contains a [feature
attribute](/feature_attribute "wikilink") with world coordinates. These
coordinates can be [points,](/Point "wikilink") [arcs](/Arc "wikilink")
or [polygons.](/Polygon "wikilink")

Vector data is most often read from [ESRI
Shapefiles](/ESRI_Shapefile "wikilink"). The following example shows how
a point vector data is configured:

`unit`<uint32>` PC4: `[`StorageName`](/StorageName "wikilink")` = "%ProjDir%/Data/pc4.shp" `
`, `[`StorageType`](/StorageType "wikilink")`     = "gdal.vect" `
`, `[`StorageReadOnly`](/StorageReadOnly "wikilink")` = "True" `
`{ `
`   `[`attribute`](/attribute "wikilink")<rdc>` geometry; `
`}`

The [StorageName](/StorageName "wikilink"),
[StorageType](/StorageType "wikilink"),
[StorageReadOnly](/StorageReadOnly "wikilink") properties are conigured
like in the above example with .csv data.

For [arc](/arc "wikilink") and [polygon](/polygon "wikilink") data, the
configuration is similar, with as only exception how the [feature
attribute](/feature_attribute "wikilink") is configured:

for arc data:

[`attribute`](/attribute "wikilink")<rdc>` geometry (arc) ;`

and for polygon data:

[`attribute`](/attribute "wikilink")<rdc>` geometry (poly) ;`

Between the () brackets the [composition](/composition "wikilink") type
need to configured.