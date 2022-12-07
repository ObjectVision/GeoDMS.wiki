---
title: StorageManager
permalink: /StorageManager/
---

If a StorageManager is configured, data is

-   [read from](/read_data "wikilink") the storage when requested in a
    view or calculation.
-   [written to](/write_data "wikilink") the storage when a [data
    item](/data_item "wikilink") is updated (results of the
    [expression](/expression "wikilink") are calculated).

Requesting data in a view triggers the [GeoDMS](/GeoDMS "wikilink") to
update items, as well as the submenu items Update Treeitem and Update
Subtree in the GeoDMS GUI.

## example

[`unit`](/unit "wikilink")<uint32>` Table `
`:   `[`StorageName`](/StorageName "wikilink")`     = "%SourceDataDir%/CBS/region.dbf"`
`,   `[`StorageType`](/StorageType "wikilink")`     = "dbf"`
`,   `[`Source`](/Source "wikilink")`          = "dbf example source"`
`,   `[`StorageReadOnly`](/StorageReadOnly "wikilink")` = "True"`
`,   `[`SyncMode`](/SyncMode "wikilink")`        = "None"`
`,   `[`SqlString`](/SqlString "wikilink")`       = "SELECT * FROM TestTable ORDER BY ID"`
`{`
`     `[`attribute`](/attribute "wikilink")<int32>` att; `
`     `[`attribute`](/attribute "wikilink")<int32>` att2 := att `[`*`](/mul "wikilink")` att, `[`DisableStorage`](/DisableStorage "wikilink")` = "True";          `
`}`

## properties

A StorageManager is configured by setting
[properties](/Property "wikilink") to a [data
item](/data_item "wikilink") or it's [parent
item](/parent_item "wikilink").

<div style="column-count:2;-moz-column-count:2;-webkit-column-count:2">

-   [StorageName](/StorageName "wikilink")
-   [StorageType](/StorageType "wikilink")
-   [Source](/Source "wikilink")
-   [StorageReadOnly](/StorageReadOnly "wikilink")
-   [DisableStorage](/DisableStorage "wikilink")
-   [SyncMode](/SyncMode "wikilink")
-   [SqlString](/SqlString "wikilink")

</div>

## formats

<div style="column-count:2;-moz-column-count:2;-webkit-column-count:2">

-   [vector data](/vector_data "wikilink") ([Shape
    files](/ESRI_Shapefile "wikilink"))
-   [grid data](/grid_data "wikilink") [GeoTiff](/GeoTiff "wikilink"),
    [ASCII grid](/ASCII_grid "wikilink"), ...)
-   [ASCII Files](/ASCII_Files "wikilink")
    ([csv](https://en.wikipedia.org/wiki/Comma-separated_values),
    fixed-length,...)
-   [xml](/xml "wikilink")
-   [dbf](/dbf "wikilink")
-   [database](/database "wikilink")
    ([PostgreSQL_PostGIS](https://en.wikipedia.org/wiki/PostgreSQL),[ODBC](https://en.wikipedia.org/wiki/Open_Database_Connectivity),..)
-   [GeoDMS own formats](/GeoDMS_own_formats "wikilink")