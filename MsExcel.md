---
title: MsExcel
permalink: /MsExcel/
---

## MsExcel Range

Example:

[`unit`](/unit "wikilink")<uint32>` Range`
`:   `[`StorageName`](/StorageName "wikilink")` = "DRIVER={Microsoft Excel Driver (*.xls)};DBQ=%projDir%/data/Sheet.xls"`
`,   `[`StorageType`](/StorageType "wikilink")` = "ODBC"`
`,   `[`SqlString`](/SqlString "wikilink")`   = "SELECT * FROM ImportSection ORDER BY ID"`
`,   `[`SyncMode`](/SyncMode "wikilink")`    = "All"     `
`{`
`      `[`attribute`](/attribute "wikilink")<int32>`   IntegerAtt;     `
`      `[`attribute`](/attribute "wikilink")<float32>` FloatAtt;      `
`      `[`attribute`](/attribute "wikilink")<bool>`    BoolAtt;      `
`      `[`attribute`](/attribute "wikilink")<string>`  StringAtt;`
`}    `

Data can be read from a named range of a Sheet in an Ms Excel file. See
the MsExcel help for how to name a range. The name of the range is used
in the FROM statement in the [SqlString](/SqlString "wikilink") property
(ImportSection in the example). For MsExcel sheets, the
[StorageName](/StorageName "wikilink") is directly configured to the
[domain unit](/domain_unit "wikilink") for the imported range.

The configuration of the DRIVER in the
[StorageName](/StorageName "wikilink") property and
[StorageType](/StorageType "wikilink") = "ODBC" is needed for the
[GeoDMS](/GeoDMS "wikilink") to recognise the file as an MsExcel ODBC
source.

The configured [attributes](/attribute "wikilink") read the columns from
the named range.