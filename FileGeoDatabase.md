---
title: FileGeoDatabase
permalink: /FileGeoDatabase/
---

## database: File Geodatabase

The file Geodatabase is a database format from
[ESRI](https://www.esri.com/en-us/home), mainly used by
[ArcGIS](https://www.arcgis.com/index.html). It is a closed and
non-documented format, but ESRI offers a Dynamic Link Library (DLL) with
an API to open File Geodatabases, called FileGDB.dll. This API can not
be used for Geodatabases produced by ArcGis versions lower than 10. The
[GeoDMS](/GeoDMS "wikilink") used a [GDAL](https://gdal.org) version
with FileGDB support enabled which communicates with this FileGDB.dll.

Example:

[`container`](/container "wikilink")` TestFGDB `
`:  `[`StorageName`](/StorageName "wikilink")`     = "%projdir%/data/test_fgdb.gdb"`
`,  `[`StorageType`](/StorageType "wikilink")`     = "gdal.vect"`
`,  `[`StorageReadOnly`](/StorageReadOnly "wikilink")` = "True"`
`,  `[`SyncMode`](/SyncMode "wikilink")`        = "AllTables"`
`{`
`    `[`unit`](/unit "wikilink")<uint32>` Query: `[`SqlString`](/SqlString "wikilink")` = "SELECT * FROM base_tbl WHERE OBJECTID_1 <= 3 ORDER BY id";`
`}`

This configuration results in a set of endogenous items for each table
and each field in the test_fgdb File Geodatabase. For each table within
the [GeoDMS](/GeoDMS "wikilink") a [unit](/unit "wikilink") is created,
used as parent and [domain unit](/domain_unit "wikilink") for the fields
in this table. For each field an [attribute](/attribute "wikilink") is
created with a [values type](/value_type "wikilink") corresponding to
the data type of the field. Geometry is used as default name for the
[feature attribute](/feature_attribute "wikilink") of a table. The
[composition](/composition "wikilink") type is derived from the meta
information of the features.

The configured Query unit results in a new [domain
unit](/domain_unit "wikilink"), based on a selection of the base_tbl.
The \* character in the [SqlString](/SqlString "wikilink") indicates all
fields are read from the table and for each field an endogenous
attribute is created in the [GeoDMS](/GeoDMS "wikilink").
[Attributes](/attribute "wikilink") can also be configured explicitly,
but only if the [values types](/value_type "wikilink") of the field
matches exactly with the configured [values
types](/value_type "wikilink") (int32 for integer, float64 for floating
points and string for strings).

## limitations in using file Geodatabases

1.  In general this format is not advised. The format is not open and if
    issues occur they can hardly be debugged.
2.  The [GeoDMS](/GeoDMS "wikilink") only supports reading data from
    file Geodatabase, not writing to.
3.  The [GeoDMS](/GeoDMS "wikilink") only reads [vector
    data](/vector_data "wikilink"), [grid data](/grid_data "wikilink")
    can not be read.