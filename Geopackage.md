---
title: Geopackage
permalink: /Geopackage/
---

## Introduction

A [**GeoPackage** (**GPKG**)](/wikipedia:GeoPackage "wikilink") is an
open, non-proprietary, platform-independent and standards-based data
format for geographic information system implemented as a [SQLite
database](/wikipedia:SQLite "wikilink") container.

The format has become popular lately and is for instance used for
basisregistraties such as the
[BRT](https://www.pdok.nl/downloads/-/article/basisregistratie-topografie-brt-topnl).

## GeoDMS

Geopackages can be read and written to with the
[GeoDMS](/GeoDMS "wikilink"). An example is the snapshot from the
[BAG](/BAG "wikilink") that we make available as geopakacge for the
<https://geoparaat.nl> project.

Since [GeoDMS](/GeoDMS "wikilink") version 7408, this geopackage is
fully made with the [GeoDMS software.](/GeoDMS "wikilink")

## Reading geopackages

Since [GeoDMS](/GeoDMS "wikilink") version 7408, the
[gdal.vect](/gdal.vect "wikilink")
[StorageManager](/StorageManager "wikilink") can be used to read
geopackages.

#### example:

`container snapshot_result`
`: `[`StorageName`](/StorageName "wikilink")`     = "%LocalDataProjDir%/snapshot_gpkg_20220101.gpkg"`
`, `[`StorageType`](/StorageType "wikilink")`     = "gdal.vect"`
`, `[`StorageReadOnly`](/StorageReadOnly "wikilink")` = "True"`
`, `[`SyncMode`](/SyncMode "wikilink")`        = "allTables",`
`, `[`DialogData`](/DialogData "wikilink")`      = "geography/point_rd";`

This configures a whole geopackage. All tables become [domain
units](/domain_unit "wikilink") and all attributes are read with default
[value types](/Value_type "wikilink").

The configuration of the [DialogData](/DialogData "wikilink")
[property](/property "wikilink") informs the
[GeoDMS](/GeoDMS "wikilink") all [geometry](/geometry "wikilink") items
use *geography/point_rd* coordinates.

## Writing geopackages

Since [GeoDMS](/GeoDMS "wikilink") version 7408, the
[gdalwrite.vect](/gdalwrite.vect "wikilink")
[StorageManager](/StorageManager "wikilink") can be used to write
geopackages.

#### example:

`container snapshot_result`
`: `[`StorageName`](/StorageName "wikilink")`     = "%LocalDataProjDir%/snapshot_gpkg_20220101.gpkg"`
`, `[`StorageType`](/StorageType "wikilink")`     = "gdalwrite.vect"`
`, `[`StorageReadOnly`](/StorageReadOnly "wikilink")` = "False"`
`{`
`   `[`unit`](/unit "wikilink")`<`[`uint32`](/uint32 "wikilink")`> ligplaats := selectie/ligplaats`
`   {`
`      `[`attribute`](/attribute "wikilink")`<`[`string`](/string "wikilink")`>         identificatie       := selectie/ligplaats/identificatie;`
`      `[`attribute`](/attribute "wikilink")<geometries/rdc>` geometry     (poly) := selectie/ligplaats/geometry_mm[geometries/rdc];`
`      `[`attribute`](/attribute "wikilink")`<`[`string`](/string "wikilink")`>         nummeraanduiding_id := selectie/ligplaats/nummeraanduiding_id;`

`      container meta`
`      {`
`         `[`attribute`](/attribute "wikilink")`<`[`string`](/string "wikilink")`>                status     (ligplaats) := selectie/ligplaats/meta/status, `[`DisableStorage`](/DisableStorage "wikilink")` = "True";`
`         `[`attribute`](/attribute "wikilink")<ligplaats_status_code>` statusCode (ligplaats) := `[`rlookup`](/rlookup "wikilink")`(Status, ligplaats_status_code/values);`
`      }`
`   }`
`   `
`   `[`unit`](/unit "wikilink")`<`[`uint32`](/uint32 "wikilink")`> ligplaats_status_code := `[`unique`](/unique "wikilink")`(ligplaats/meta/status)`
`   {`
`      `[`attribute`](/attribute "wikilink")`<`[`uint32`](/uint32 "wikilink")`> code  := id(.);`
`      `[`attribute`](/attribute "wikilink")`<`[`string`](/string "wikilink")`> label := values;`
`   }`
`...`
`}`

This example shows a part of the configuration of a BAG snapshot written
to a geopackage.

All [domain units](/Domain_unit "wikilink") configured become tables in
the geopackage, and all direct or indirect
[subitems](/Subitem "wikilink") with the same [domain
unit](/domain_unit "wikilink") are stored as attributes in these tables.

By configuring the [DisableStorage](/DisableStorage "wikilink") = "True"
property for the meta status [attribute](/attribute "wikilink"), the
attribute is not written to the geopackage.