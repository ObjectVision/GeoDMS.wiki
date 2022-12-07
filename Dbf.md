---
title: Dbf
permalink: /Dbf/
---

DBF files can be read with the gdal.vect
[StorageManager](/StorageManager "wikilink") and read and writen to with
the DBF [StorageManager](/StorageManager "wikilink").

## DBF StorageManager

Example:

[`unit`](/unit "wikilink")<uint32>` Table: StorageName = "%projDir%/data/DBF.dbf",`
`{`
`   `[`attribute`](/attribute "wikilink")<int32>`   IntegerAtt;     `
`   `[`attribute`](/attribute "wikilink")<float32>` FloatAtt;      `
`   `[`attribute`](/attribute "wikilink")<bool>`    BoolAtt;        `
`   `[`attribute`](/attribute "wikilink")<string>`  StringAtt;      `
`}`

## Gdal.vect StorageManager

It is advised to use the gdal.vect StorageManager for reading large DBF
files as it supports segmented data.

Example:

[`unit`](/unit "wikilink")<uint32>` Table`
`:   `[`StorageName`](/StorageName "wikilink")` = "%projDir%/data/DBF.dbf",`
`,   `[`StorageType`](/StorageType "wikilink")` = "gdal.vect"`
`{`
`  `[`attribute`](/attribute "wikilink")<int32>`   IntegerAtt;     `
`  `[`attribute`](/attribute "wikilink")<float32>` FloatAtt;      `
`  `[`attribute`](/attribute "wikilink")<bool>`    BoolAtt;        `
`  `[`attribute`](/attribute "wikilink")<string>`  StringAtt;      `
`}`

[Value types](/Value_Type "wikilink") for dbf storages the [value
types](/value_type "wikilink") of the [values
units](/values_unit "wikilink") in the [GeoDMS](/GeoDMS "wikilink")
should match with regard to the data types of the attributes in the dbf
file.

The following [value types](/value_type "wikilink") are allowed for the
dbf data types:

-   (u)int8/16/32/64 for byte, integer and long integer
-   float32/64 for single/double
-   bool for boolean
-   string for string

Other data types (for example date) can not (yet) be read from dbf
storages.