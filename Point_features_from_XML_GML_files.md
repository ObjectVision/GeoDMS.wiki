---
title: Point features from XML_GML files
permalink: /Point_features_from_XML_GML_files/
---

This example shows how point data can be read and processed from a
[GML](https://en.wikipedia.org/wiki/Geography_Markup_Language) data
source. The example reads and processes verblijfsobject geometries from
the [BAG](/Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink").

[`container`](/container "wikilink")` vbo`
`{`
`   `[`attribute`](/attribute "wikilink")<string>` FileName(File):`
`      ['9999VBO08012016-000001.xml','9999VBO008012016-000003.xml'];`
`   `[`attribute`](/attribute "wikilink")<String>` XmlData (File)`
`   :   `[`StorageType`](/StorageType "wikilink")` = "strfiles"`
`   ,   `[`StorageName`](/StorageName "wikilink")` = "%SourceDataDir%/BAG";`

`   `[`container`](/container "wikilink")` ParsedXML := parse_xml(XmlData, scheme);`

`   `[`unit`](/unit "wikilink")<uint32>` vbo := ParsedXML/bag_LVC_Verblijfsobject`
`   {`
`      `[`attribute`](/attribute "wikilink")<string>`  gml_pos := ParsedXML/bag_LVC_Verblijfsobject/gml_pos;`
`      `[`attribute`](/attribute "wikilink")<float64>` x       := ReadElems(gml_pos, float64, const(0,.))`
`      {`
`         `[`attribute`](/attribute "wikilink")<uint32>` ReadPos (vbo); `
`         // explict configuration of ReadPos item `
`         // is necessary to find vbo `[`unit`](/unit "wikilink")
`      }`
`      `[`attribute`](/attribute "wikilink")<float64>` y := ReadElems(gml_pos, float64, x/ReadPos)`
`      {`
`         `[`attribute`](/attribute "wikilink")<uint32>` ReadPos (vbo);`
`      }`
`      `[`attribute`](/attribute "wikilink")<rdc_mm>` geometry_mm := point(round(y * 1000.0), round(x * 1000.0), rdc_mm);`

`      `[`template`](/template "wikilink")` scheme`
`      {`
`         `[`unit`](/unit "wikilink")<uint32>` bag_LVC_Verblijfsobject `
`         {`
`            `[`attribute`](/attribute "wikilink")<string>` bag_LVC_identificatie;`
`            `[`attribute`](/attribute "wikilink")<string>` gml_pos;`
`         }`
`      }`
`   }`
`}`