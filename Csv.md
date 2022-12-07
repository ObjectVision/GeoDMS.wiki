---
title: Csv
permalink: /Csv/
---

A comma-separated values (csv) file stores tabular data (numbers and
text) in plain text. It is a common data exchange format that is widely
supported.

## Reading csv files

The [GeoDMS](/GeoDMS "wikilink") supports two ways of reading csv files:

-   [gdal.vect](/gdal.vect "wikilink"): for most csv files, we advice to
    use the [gdal.vect](/gdal.vect "wikilink")
    [StorageManager](/StorageManager "wikilink") to read csv files.
-   [TableChopper](/TableChopper_(read_ascii_file) "wikilink"): we
    advice to use the
    [TableChopper](/TableChopper_(read_ascii_file) "wikilink") to read
    csv files:
    -   If your csv file contains other separators than comma or
        semicolon, or
    -   If your csv is very large (for performance reasons)

### gdal.vect

The following example shows how to read a .csv file with the
[gdal.vect](/gdal.vect "wikilink")
[StorageManager](/StorageManager "wikilink")

#### example

[`unit`](/unit "wikilink")`<`[`uint32`](/uint32 "wikilink")`> pc6`
`:  `[`StorageName`](/StorageName "wikilink")`     = "%SourceDataDir%/CBS/pc6_data.csv"`
`,  `[`StorageType`](/StorageType "wikilink")`     = "gdal.vect";`
`,  `[`StorageReadOnly`](/StorageReadOnly "wikilink")` = "True";`

All [attributes](/attribute "wikilink") from the csv files are read. The
name is default derived from the first (header) row, the default [value
type](/value_type "wikilink") for all
[attributes](/attribute "wikilink") will be string. Use [conversion
functions](/conversion_functions "wikilink") to cast the data to
requested [values units](/values_unit "wikilink").

In case a .csvt file is available, [Values
units](/Values_unit "wikilink") that match the [value
types](/value_type "wikilink") of the data van be directly configured. A
.csvt can be written with [GDAL](/GDAL_update "wikilink"), with the
configuration:

[`attribute`](/attribute "wikilink")`<`[`string`](/string "wikilink")`> GDAL_LayerCreationOptions (optionSet) : ["CREATE_CSVT=YES"];  `

In earlier [GeoDMS](/GeoDMS "wikilink") versions a geometry
[attribute](/attribute "wikilink") was added, usually containing null
values. This attribute can be ignored for csv files.

Data can be read from comma and semicolon separated csv files with the
gdal.vect [StorageManager](/StorageManager "wikilink").

#### options

Since [GeoDMS](/GeoDMS "wikilink") version 7408, GDAL options
(GDAL_Options) can be configured for reading different csv files. See:
<https://gdal.org/drivers/vector/csv.html?highlight=csv> for a full list
of all open options.

Some examples on how to use these options are presented here:

`container noheader`
`{`
`   `[`unit`](/unit "wikilink")`<`[`uint32`](/uint32 "wikilink")`>      optionSet := `[`range`](/range "wikilink")`(`[`uint32`](/uint32 "wikilink")`, 0, 1);`
`   `[`attribute`](/attribute "wikilink")`<`[`string`](/string "wikilink")`> GDAL_Options (optionSet) : [ 'HEADERS=NO'];`

`   `[`unit`](/unit "wikilink")`<`[`uint32`](/uint32 "wikilink")`> pc6_ignore_header`
`   : `[`StorageName`](/StorageName "wikilink")`     = "%SourceDataDir%/CBS/pc6_data.csv"`
`   , `[`StorageType`](/StorageType "wikilink")`     = "gdal.vect";`
`   , `[`StorageReadOnly`](/StorageReadOnly "wikilink")` = "True";`
`}`

`container emptyvalues`
`{`
`   `[`unit`](/unit "wikilink")`<`[`uint32`](/uint32 "wikilink")`>      optionSet := `[`range`](/range "wikilink")`(`[`uint32`](/uint32 "wikilink")`, 0, 1);`
`   `[`attribute`](/attribute "wikilink")`<`[`string`](/string "wikilink")`> GDAL_Options (optionSet) : [ 'EMPTY_STRING_AS_NULL=YES'];`

`   `[`unit`](/unit "wikilink")<uint32>` pc6_empty_string_as_null`
`   : `[`StorageName`](/StorageName "wikilink")`     = "%SourceDataDir%/CBS/pc6_data.csv"`
`   , `[`StorageType`](/StorageType "wikilink")`     = "gdal.vect";`
`   , `[`StorageReadOnly`](/StorageReadOnly "wikilink")` = "True";`
`}`

The first example configures a source file in which the header is
ignored. The resulting field names will then be: *field_1, field_2..
field_n*.

The second example configures how empty cells are treated. By default
the become empty strings, by configuring the option:
EMPTY_STRING_AS_NULL=YES, they become [Null values](/Null "wikilink")

Multiple GDAL_Options can be configured in your optionSet, use a comma
as separator.

We advice to use different containers for configuring csv files with
different open options.

## Writing csv files

The [GeoDMS](/GeoDMS "wikilink") supports two ways of writing csv files:

-   [gdalwrite.vect](/gdalwrite.vect "wikilink"): since
    [GeoDMS](/GeoDMS "wikilink") version 7408, we advice to use the
    [gdalwrite.vect](/gdalwrite.vect "wikilink")
    [StorageManager](/StorageManager "wikilink") to write most csv
    files.
-   [TableComposer](/TableComposer_(write_ascii_file) "wikilink"): we
    advice to use the
    [TableComposer](/TableComposer_(write_ascii_file) "wikilink") to
    write csv files.
    -   If you need more flexibility in the contents of the header
        line(s) and/or body text, or
    -   If you want another seperator as semicollon or comma, or
    -   If your csv is very large (for performance reasons)

### gdalwrite.vect

The following example shows how to write a .csv file with the
[gdalwrite.vect](/gdalwrite.vect "wikilink")
[StorageManager](/StorageManager "wikilink")

#### example

[`unit`](/unit "wikilink")`<`[`uint32`](/uint32 "wikilink")`> pc6_export := src/pc6`
`, `[`StorageName`](/StorageName "wikilink")`     = "%localDataProjDir%/export_semicolon.csv"`
`, `[`StorageType`](/StorageType "wikilink")`     = "gdalwrite.vect"`
`, `[`StorageReadOnly`](/StorageReadOnly "wikilink")` = "false"`
`{`
`   `[`attribute`](/attribute "wikilink")`<`[`uint32`](/uint32 "wikilink")`>  IntegerAtt := `[`const`](/const "wikilink")`(1, .);`
`   `[`attribute`](/attribute "wikilink")`<`[`float32`](/float32 "wikilink")`> FloatAtt   := `[`const`](/const "wikilink")`(1f, .);`
`   `[`attribute`](/attribute "wikilink")`<`[`string`](/string "wikilink")`>  StringAtt  := `[`const`](/const "wikilink")`("A", .);`
`   `[`attribute`](/attribute "wikilink")`<`[`bool`](/bool "wikilink")`>    BoolAtt    := `[`const`](/const "wikilink")`(true, .);`
`}`

Attributes of all [value types](/Value_Type "wikilink"), except for
values types of the point group, are written to a csv file. This applies
to both the direct as the indirect [subitems](/Subitem "wikilink").

The resulting file will contain one header line with the name of each
attribute. By default a semicolon is used as seperator and all
attributes will be double quoted.

#### options

Since [GeoDMS](/GeoDMS "wikilink") version 7408, GDAL options
(GDAL_LayerCreationOptions) can be configured for writing different csv
files. See: <https://gdal.org/drivers/vector/csv.html?highlight=csv> for
a full list of all creation options.

Some examples on how to use these options are presented here:

`container comma`
`{`
`   `[`unit`](/unit "wikilink")`<`[`uint32`](/uint32 "wikilink")`> optionSet := `[`range`](/range "wikilink")`(`[`uint32`](/uint32 "wikilink")`, 0, 1);`
`   `[`attribute`](/attribute "wikilink")`<`[`string`](/string "wikilink")`> GDAL_LayerCreationOptions (optionSet) : ["SEPARATOR=COMMA"];;`
` `
`   `[`unit`](/unit "wikilink")`<`[`uint32`](/uint32 "wikilink")`> pc6_export := src/pc6`
`   , `[`StorageName`](/StorageName "wikilink")`     = "%localDataProjDir%/export_comma.csv"`
`   , `[`StorageType`](/StorageType "wikilink")`     = "gdalwrite.vect"`
`   , `[`StorageReadOnly`](/StorageReadOnly "wikilink")` = "false"`
`   {`
`      `[`attribute`](/attribute "wikilink")`<`[`uint32`](/uint32 "wikilink")`>  IntegerAtt := `[`const`](/const "wikilink")`(1, .);`
`      `[`attribute`](/attribute "wikilink")`<`[`float32`](/float32 "wikilink")`> FloatAtt   := `[`const`](/const "wikilink")`(1f, .);`
`      `[`attribute`](/attribute "wikilink")`<`[`string`](/string "wikilink")`>  StringAtt  := `[`const`](/const "wikilink")`("A", .);`
`      `[`attribute`](/attribute "wikilink")`<`[`bool`](/bool "wikilink")`>    BoolAtt    := `[`const`](/const "wikilink")`(true, .);`
`   }`
`}`

`container geometry_as_wkt`
`{`
`   `[`unit`](/unit "wikilink")`<`[`uint32`](/uint32 "wikilink")`> optionSet := `[`range`](/range "wikilink")`(`[`uint32`](/uint32 "wikilink")`, 0, 3);`
`   `[`attribute`](/attribute "wikilink")`<`[`string`](/string "wikilink")`> GDAL_LayerCreationOptions (optionSet) : ["GEOMETRY=AS_WKT", "GEOMETRY_NAME=GEOMETRY", "CREATE_CSVT=YES"];`

`   `[`unit`](/unit "wikilink")`<`[`uint32`](/uint32 "wikilink")`> poly := EsriShape/Polygon`
`   , `[`StorageName`](/StorageName "wikilink")`     = "%localDataProjDir%/poly.csv"`
`   , `[`StorageType`](/StorageType "wikilink")`     = "gdalwrite.vect"`
`   , `[`StorageReadOnly`](/StorageReadOnly "wikilink")` = "false"`
`   {`
`      `[`attribute`](/attribute "wikilink")`<`[`fpoint`](/fpoint "wikilink")`> geometry (poly) := EsriShape/Polygon/Geometry;`
`      `[`attribute`](/attribute "wikilink")`<`[`string`](/string "wikilink")`> label           := EsriShape/Polygon/Label;`
`   }`
`}`

The first example show how to configure a csv file with a comma as
separator.

The second example shows how you can also write a
[vector](/Vector_data "wikilink") [geometry](/geometry "wikilink") to a
csv file (point, line and polygon). The data will be written als
well-known textformat (WKT).

The second option in this examples configures the name in the csv file
with the WKT. The third option indicates that a .csvt is also written
with exported attribute names.

We advice to use different containers for configuring csv files with
different creation options.