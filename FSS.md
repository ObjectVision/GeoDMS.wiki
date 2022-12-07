---
title: FSS
permalink: /FSS/
---

The [GeoDMS](/GeoDMS "wikilink") can read and write data from an own
primary data format, called FSS, with the FSS
[StorageManager](/StorageManager "wikilink"). This format has the
following advantages:

1.  It is a binary, fast format.
2.  It can store [vector](/Vector_data "wikilink"),
    [grid](/Grid "wikilink") and non spatial data.
3.  It supports the hierarchical structures of
    [GeoDMS](/GeoDMS "wikilink") configurations.
4.  It support both storing and reading [tiled/segmented
    data](/tile "wikilink").

The disadvantage of the format is that is is only supported by the
[GeoDMS](/GeoDMS "wikilink"). We therefore advice to use the FSS as
exchange format between [GeoDMS](/GeoDMS "wikilink") projects.

## example

### Writing FSS:

[`unit`](/unit "wikilink")<uint32>` place := XML/woonplaats/ParsedXML/bag_LVC_Woonplaats`
`,   `[`StorageName`](/StorageName "wikilink")` = "= FSSDir + '/place.fss'"`
`{`
`   `[`attribute`](/attribute "wikilink")<rdc_mm>` geom (polygon) := XML/woonplaats/geoBuilder/result;`
`   `[`attribute`](/attribute "wikilink")<string>` id             := bag_LVC_identificatie;`
`   `[`attribute`](/attribute "wikilink")<string>` name           := bag_LVC_woonplaatsNaam;`

`   `[`container`](/container "wikilink")` meta`
`   {`
`      `[`attribute`](/attribute "wikilink")<string>` status (..) := bag_LVC_woonplaatsStatus;`
`   }`
`}`

### Reading FSS:

[`unit`](/unit "wikilink")<uint32>` place`
`:   `[`StorageName`](/StorageName "wikilink")`     = "= FSSDir + '/place.fss'"`
`,   `[`StorageReadOnly`](/StorageReadOnly "wikilink")` = "True"`
`{`
`   `[`attribute`](/attribute "wikilink")<geometries/rdc_mm>` geom (polygon);`
`   `[`attribute`](/attribute "wikilink")<string>`            id;`
`   `[`attribute`](/attribute "wikilink")<string>`            name;`

`   `[`container`](/container "wikilink")` meta`
`   {`
`      `[`attribute`](/attribute "wikilink")<string>` status (..);`
`   }`
`}`

A FSS Storage always need to configured for a [unit](/unit "wikilink")
as in the storage the number of entries is stored. Configuring a FSS for
a container results in an error while reading the data.

The three [attributes](/attribute "wikilink") geom, id and name are
stored as files with their name and .dmsdata extension in the
woonplaats.fss folder (or with their name and a consecutive number in
case of [tiled/segmented data](/tile "wikilink")) .

The [attribute](/attribute "wikilink") status is stored in a subfolder
woonplaats.fss/meta. If data is stored in such subfolders, reading the
data from the fss files requires this same hierarchy in your
configuration (as in the example).

The [value types](/value_type "wikilink") of the
[attributes](/attribute "wikilink") read from the fss files need to
match with the [value types](/value_type "wikilink") of the writing
configuration script. Use this script to determine these [value
types](/value_type "wikilink") and the hierarchy of the fss storage.

#### Reading FSS with a subfolder using a for each loop

[`unit`](/unit "wikilink")<uint32>` place`
`:   `[`StorageName`](/StorageName "wikilink")`     = "= FSSDir + '/place.fss'"`
`,   `[`StorageReadOnly`](/StorageReadOnly "wikilink")` = "True"`
`{`
`   `[`attribute`](/attribute "wikilink")<geometries/rdc_mm>` geom (polygon);`
`   `[`attribute`](/attribute "wikilink")<string>`            id;`
`   `[`attribute`](/attribute "wikilink")<string>`            name;`

`   `[`container`](/container "wikilink")` meta :=`
`      for_each_ndv(`
`          status_types/name`
`          , place`
`          , string`
`      );`
`}`