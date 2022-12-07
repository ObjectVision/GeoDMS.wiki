---
title: TableChopper Decimal Seperator
permalink: /TableChopper_Decimal_Seperator/
---

The [TableChopper](/TableChopper_(read_ascii_file) "wikilink") can be
used to read ASCII files, both with a **point** (default) and a
**comma** as decimal separator.

The next example script assumes a point as decimal separator.

[`container`](/container "wikilink")` Data := `
`   for_each_nedv(`
`       Field/Name`
`      ,'ReadElems(`
`          BodyLines`
`         ,string`
`         ,'+ MakeDefined(`
`             Field/Name[ID(Field)-1]+'/ReadPos'`
`            ,'const(0,Domain)'`
`         )+'`
`      )'`
`      ,Domain`
`      ,string`
`   );`

To read files with a comma as separator, edit the following code:

[`container`](/container "wikilink")` Data := `
`   for_each_nedv(`
`        Field/Name`
`       ,'ReadElems(`
`           BodyLines`
`          ,string`
`          ,'+MakeDefined(`
`              Field/Name[ID(Field)-1]+'/ReadPos'`
`             ,'const(0,Domain)'`
`          )+',1`
`       )'`
`       ,Domain`
`       ,string`
`  );`

Be aware of the last [argument](/argument "wikilink") of the
[ReadElems](/ReadElems "wikilink") function (in bold and italic). This
last [argument](/argument "wikilink") is optional, with two possible
values:

-   0 (default value): indicating a point is considered as decimal
    separator.
-   1: indicating a comma is considered as decimal separator.