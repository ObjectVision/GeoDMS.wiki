---
title: TableChopper (read ascii file)
permalink: /TableChopper_(read_ascii_file)/
---

*[Configuration examples](/Configuration_examples "wikilink"):
TableChopper*

## introduction

The TableChopper is a scriptblock using the [Str
StorageManager](/Str_StorageManager "wikilink") and a set of
[GeoDMS](/GeoDMS "wikilink") functions to **read** data from a delimited
[\|ASCII file](/ASCII_Files "wikilink").

Delimited [ASCII Files](/ASCII_Files "wikilink") are often
[csv](/Csv "wikilink") files. The [gdal.vect](/gdal.vect "wikilink")
[StorageManager](/StorageManager "wikilink") is advised to read these
files, use the TableChopper for very large files or for files with other
separators as comma or semicolon.

To write data to delimited [ASCII Files](/ASCII_Files "wikilink"), use
the [TableComposer](/TableComposer_(write_ascii_file) "wikilink").

To read data from non-delimited fixed length ASCII files, use the [Xdb
StorageManager](/Xdb_StorageManager "wikilink").

## example

[`container`](/container "wikilink")` TableChopper`
`{`
`   `[`parameter`](/parameter "wikilink")<string>` filename := '%projdir%/data/TableChopper.csv';`
`   `[`unit`](/unit "wikilink")<uint8>`       domain : nrofrows = 5;`
`   `[`parameter`](/parameter "wikilink")<string>` fieldseparator := ';';`

`   `[`parameter`](/parameter "wikilink")<string>` filedata`
`   :  `[`StorageType`](/StorageType "wikilink")`   = "str"`
`   ,  `[`StorageName`](/StorageName "wikilink")` = "=filename";`

`  `[`parameter`](/parameter "wikilink")<string>` headerline := readLines(filedata, void, 0);`
`       `
`  `[`unit`](/unit "wikilink")<uint32>` field := Range(uint32, 0, strcount(headerline, fieldseparator) + 1)`
`   {`
`      `[`attribute`](/attribute "wikilink")<string>` name := ReadArray(headerline , field, string, 0);`
`   }`
`        `
`  `[`attribute`](/attribute "wikilink")<string>` bodylines (domain) := readLines(filedata, domain, headerline/ReadPos);`
`        `
`  `[`container`](/container "wikilink")` data := for_each_nedv(`
`          field/name`
`         ,'ReadElems(`
`             BodyLines`
`            ,string`
`            ,'+ MakeDefined(field/name[id(field)-1] + '/ReadPos','const(0, domain)')+'`
`         )'`
`         ,domain`
`         ,string`
`      );`
`}`

## explanation

-   The *filename* [parameter](/parameter "wikilink") refers to the
    [ASCII file](/ASCII_Files "wikilink") being read.
-   The uint8 configured [domain unit](/domain_unit "wikilink"):
    *domain* is used as [domain unit](/domain_unit "wikilink") for the
    resulting [attributes](/attribute "wikilink"), in the example with a
    [cardinality](/cardinality "wikilink") of 5.
-   The *fieldseparator* parameter configures the separator used in the
    ASCII file between the fields.

When the TableChopper is used as a template to read multiple files,
these first three items are often used as [case
parameters](/Case_parameter "wikilink").

-   The *filedata* string [parameter](/parameter "wikilink") refers to
    all the data from the [ASCII file](/ASCII_Files "wikilink"). It is
    read with the [Str StorageManager](/Str_StorageManager "wikilink").
-   The parameter *headerline* will read the first line from the
    filedata parameter.
-   The [domain unit](/domain_unit "wikilink") *field* is configured
    with as [subitem](/subitem "wikilink") *name*. This name
    [attribute](/attribute "wikilink") contains the names of the fields
    read from the header of the [ASCII file](/ASCII_Files "wikilink").
-   The *bodylines* [attribute](/attribute "wikilink") will read the
    other (none header) lines from the filedata parameter.

The resulting data container will result in a
[subitem](/subitem "wikilink") for each field. The bodylines
[attribute](/attribute "wikilink") is split up in the separate values
per field. The resulting [items](/tree_item "wikilink") are all string
[attributes](/attribute "wikilink"). Use conversion functions to convert
the string values to desired [values
units](/values_unit "wikilink")/[value types](/value_type "wikilink")