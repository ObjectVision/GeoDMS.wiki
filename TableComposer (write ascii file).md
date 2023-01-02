---
title: TableComposer (write ascii file)
permalink: /TableComposer_(write_ascii_file)/
---

*[Configuration examples](/Configuration_examples "wikilink"):
TableComposer*

## introduction

The TableComposer is a scriptblock using the [Str
StorageManager](/Str_StorageManager "wikilink") and a set of
[GeoDMS](/GeoDMS "wikilink") functions to **write** data from a
delimited [ASCII file](/ASCII_Files "wikilink").

The TableComposer is used to write data, use the
[TableChopper](/TableChopper_(read_ascii_file) "wikilink") to read data
from delimited [ASCII file](/ASCII_Files "wikilink").

## example

1\) container for exporting header with names and values in .csv file

[`container`](/container "wikilink")` TableComposer`
`{`
`  `[`unit`](/unit "wikilink")<uint32>` context := ExportDomain; //`<span style="color:#008800">` assume ExportDomain is a configured domain unit with two attributes as subitems: id & dist`</span>
`  `[`parameter`](/parameter "wikilink")<string>` fieldlist      := 'id;Dist';`
`  `[`parameter`](/parameter "wikilink")<string>` fieldseparator := ';';`
`  `[`parameter`](/parameter "wikilink")<string>` filename       := '%LocalDataProjDir%/dist.csv';`

`   `[`unit`](/unit "wikilink")<uint32>` field := range(uint32, 0,strcount(fieldlist, ';') +1)`
`   {`
`       `[`attribute`](/attribute "wikilink")<string>` name := ReadArray(FieldList, ., string, 0);`
`   }`
`  `[`parameter`](/parameter "wikilink")<string>` newline := '\n';`
`  `[`parameter`](/parameter "wikilink")<string>` header  := FieldList;`
`  `[`attribute`](/attribute "wikilink")<string>` body (context) := = AsList(`
`        +'string(context/' + field/name + ')',' + '+quote(fieldseparator)+' +'`
`     );`
` `
`  `[`parameter`](/parameter "wikilink")<string>` result := header + newline + AsList(body, newline)`
`  ,  `[`StorageName`](/StorageName "wikilink")` = "= filename"`
`  ,  `[`StorageType`](/StorageType "wikilink")` = "str";`
`}`

2\) template for exporting header with names and metric and values in
.csv file

` `[`template`](/template "wikilink")` TableComposerWithMetric`
` {`
`     `<span style="color:#008800">`// begin case parameters `</span>
`     `[`unit`](/unit "wikilink")<uint32>` table;`
`     `[`parameter`](/parameter "wikilink")<string>` fieldlist;`
`     `[`parameter`](/parameter "wikilink")<string>` filename;`
`    `<span style="color:#008800">` // end   case parameters `</span>

`     `[`container`](/container "wikilink")` impl: isHidden = "True"`
`     {`
`         `[`unit`](/unit "wikilink")<uint32>` field := range(uint32,0,strcount(fieldlist,';')+1)`
`         {`
`            `[`attribute`](/attribute "wikilink")<string>` FieldDescr  := ReadArray(fieldlist,.,string,0);`
`            `[`attribute`](/attribute "wikilink")<uint32>` SepPos      := strpos(FieldDescr, ':');`
`            `[`attribute`](/attribute "wikilink")<string>` name        := IsDefined(SepPos) ? substr(FieldDescr, 0, SepPos): FieldDescr;`
`            `[`attribute`](/attribute "wikilink")<string>` NameInTable := IsDefined(SepPos) ? substr(FieldDescr, SepPos+1, strlen(FieldDescr)) : FieldDescr;`
`            `[`attribute`](/attribute "wikilink")<string>` metric      :=  ='union_data(.,'+`
`                                                               AsList('+PropValue(ValuesUnit(table/' +  impl/Field/NameInTable +'),' + quote('metric') + ')', ',')+`
`                                                          ')';`
`           }`
`        }`
`        `[`parameter`](/parameter "wikilink")<string>` header := AsList(Quote(impl/Field/name +(impl/field/metric==`*`?`*` : ' [' + impl/Field/metric +']')), ';');`

`        `[`parameter`](/parameter "wikilink")<string>` body_expr    := AsList('AsExprList(table/' + impl/field/NameInTable + ', id(table))',' +`*`;`*`+ ');`
`        `[`attribute`](/attribute "wikilink")<string>` body (table) := =body_expr;`
`        `[`parameter`](/parameter "wikilink")<string>` result := header + '\n' + AsList(body+'\n', '')`
`        , `[`StorageName`](/StorageName "wikilink")` = "=filename"`
`        , `[`StorageType`](/StorageType "wikilink")` = "str";`
` }`

## Explanation

-   The *context* [unit](/unit "wikilink") refers to the configured
    [domain unit](/domain_unit "wikilink") *ExportDomain*. All
    [attributes](/attribute "wikilink") to be exported need to be
    configured as direct [subitems](/subitem "wikilink") of this [domain
    unit](/domain_unit "wikilink").
-   The *fieldlist* [parameter](/parameter "wikilink") configures the
    names of the [attributes](/attribute "wikilink") to be exported,
    semicolon delimited.
-   The *fieldseparator* [parameter](/parameter "wikilink") configures
    the separator used in the ASCII file between the fields. In most
    cases the semicolon is used.
-   The *filename* [parameter](/parameter "wikilink") configures the
    file name to be exported. In the example a
    [placeholder](/Folders_and_Placeholders "wikilink") for the file
    path is used.

When the TableComposer is used as a template to write multiple files,
these first three items are often used as [case
parameters](/Case_parameter "wikilink").

-   The *field* unit is the [domain unit](/domain_unit "wikilink") of
    the set of fields to be exported. In this example the
    [cardinality](/cardinality "wikilink") of this
    [domain](/domain_unit "wikilink") is two, derived from the number of
    semicolons in the fieldlist string value. The field unit has one
    [subitem](/subitem "wikilink"): the *name* of the field (in this
    example: *id* and *Dist*). These names are read with the
    [ReadArray](/ReadArray "wikilink") function from the fieldlist
    string value.
-   A [parameter](/parameter "wikilink") newline is configured with as
    [expression](/expression "wikilink") : \\n. This code indicates a
    new line character and is used to split the contents of the
    resulting file over multiple lines.
-   The *header* [parameter](/parameter "wikilink") refers to the
    fieldlist parameter.
-   The *body* [parameter](/parameter "wikilink") will contain the
    actual primary data from the [attributes](/attribute "wikilink") to
    be exported. The contents of the [attributes](/attribute "wikilink")
    are concatenated, with the fieldseperator as delimiter (in the
    example a semicolon is used). With the [AsList](/AsList "wikilink")
    function, the concatenated values are combined to one string per
    element.
-   The *result* [parameter](/parameter "wikilink") combines the header,
    a new line and the body as a string
    [parameter](/parameter "wikilink"), separated by new lines. The
    [StorageName](/StorageName "wikilink") and the
    [StorageType](/StorageType "wikilink") properties are configured for
    the *result* [parameter](/parameter "wikilink").

## Optional extra lines

Other [properties](/property "wikilink") can also be exported to the
delimited ASCII file. The example shows how to add an extra line between
the header and the body with the [metric](/metric "wikilink") of the
[attributes](/attribute "wikilink") to be exported.

[`parameter`](/parameter "wikilink")<string>` metric := =AsList(`
`       quote('[')+'+PropValue(`
`         ValuesUnit(context/' + field/name +')`
`         ,' + quote('metric') + '`
`      ) + ' + quote(']' )`
`      , '+' + quote(fieldseparator) + '+' `
`   );`

This parameter results in the [metric](/metric "wikilink") of each
exported [attribute](/attribute "wikilink") between square brackets,
separated by the fieldseparator [parameter](/parameter "wikilink").

To add this [parameter](/parameter "wikilink") to the resulting file,
replace the configuration of the resulting
[parameter](/parameter "wikilink") result by:

[`parameter`](/parameter "wikilink")<string>` result := header + newline + metric + newline + AsList(body, newline )`
`,  `[`StorageName`](/StorageName "wikilink")` = "=FileName"`
`,  `[`StorageType`](/StorageType "wikilink")` = "str";`