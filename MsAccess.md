---
title: MsAccess
permalink: /MsAccess/
---

## MsAccess Database

Example:

[`container`](/container "wikilink")` DataBase`
`:  `[`StorageName`](/StorageName "wikilink")` = "%projDir%/data/DB.mdb"`
`,  `[`SyncMode`](/SyncMode "wikilink")`    = "None"    `
`{`
`   `[`unit`](/unit "wikilink")<uint32>` Table: `[`SqlString`](/SqlString "wikilink")` = "SELECT * FROM TestTable ORDER BY ID"`
`   {`
`      `[`attribute`](/attribute "wikilink")<int32>`   IntegerAtt;     `
`      `[`attribute`](/attribute "wikilink")<float32>` FloatAtt;      `
`      `[`attribute`](/attribute "wikilink")<bool>`    BoolAtt;        `
`      `[`attribute`](/attribute "wikilink")<string>`  StringAtt;      `
`   }`
`}`
`   `

With the [StorageName](/StorageName "wikilink") property the database
name is configured for the DataBase container. The
[GeoDMS](/GeoDMS "wikilink") recognises the .mdb extension as an
MsAccess database and uses the [ODBC StorageManager](/ODBC "wikilink")
to read the data.

In the DataBase [container](/container "wikilink"), [domain
units](/domain_unit "wikilink") are configured for each relevant table
and or view/query in the database. The number of elements of these units
is derived from the number of records in the data source.