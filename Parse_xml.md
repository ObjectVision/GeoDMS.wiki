---
title: Parse xml
permalink: /Parse_xml/
---

*[File, Folder and Read
functions](/File,_Folder_and_Read_functions "wikilink") parse_xml*

## syntax

-   parse_xml(*string_dataitem*, *xml_scheme*)

## definition

parse_xml(*string_dataitem*, *xml_scheme*) **parses** the contents of
the [argument](/argument "wikilink") *string_dataitem* with **XML data**
into a set of configured [attributes](/attribute "wikilink"), based on
the *xml_scheme* [argument](/argument "wikilink").

## applies to

-   [data item](/data_item "wikilink") *string_dataitem* with [value
    type](/value_type "wikilink") string
-   [template](/template "wikilink") *xml_scheme*, with xml scheme
    information for the *string_dataitem*.

## condition

The [template](/template "wikilink") used as second
[argument](/argument "wikilink") of the xml_parse function may not
contain any [expression](/expression "wikilink"). If calculations are
needed, configure them outside the scope of the template.

## example

[`attribute`](/attribute "wikilink")<string>` FileName(File): ['9999OPR08012016-000001.xml','9999OPR08012016-000003.xml'];`
[`attribute`](/attribute "wikilink")<string>` XmlData(File)`
`:   `[`StorageType`](/StorageType "wikilink")` = "strfiles"`
`,   `[`StorageName`](/StorageName "wikilink")` = "%SourceDataDir%/BAG";`

[`template`](/template "wikilink")` scheme`
`{`
`   `[`unit`](/unit "wikilink")<uint32>` bag_LVC_OpenbareRuimte `
`   {`
`      `[`attribute`](/attribute "wikilink")<string>` bag_LVC_identificatie;`
`      `[`attribute`](/attribute "wikilink")<string>` bag_LVC_OpenbareRuimteNaam;`
`      `[`attribute`](/attribute "wikilink")<string>` bag_LVC_openbareRuimteType;`

`      `[`unit`](/unit "wikilink")<uint32>` bag_LVC_gerelateerdeWoonplaats`
`      {`
`         `[`attribute`](/attribute "wikilink")<string>` bag_LVC_identificatie;`
`      }`

`      `[`attribute`](/attribute "wikilink")<string>` bag_LVC_openbareruimteStatus;`
`      `[`attribute`](/attribute "wikilink")<string>` bag_LVC_aanduidingRecordInactief;`
`      `[`attribute`](/attribute "wikilink")<string>` bag_LVC_aanduidingRecordCorrectie;`
`      `[`attribute`](/attribute "wikilink")<string>` bag_LVC_officieel;`
`      `[`attribute`](/attribute "wikilink")<string>` bag_LVC_inOnderzoek;`
`      `[`attribute`](/attribute "wikilink")<string>` bagtype_begindatumTijdvakGeldigheid;`
`      `[`attribute`](/attribute "wikilink")<string>` bagtype_einddatumTijdvakGeldigheid;`
`      `[`attribute`](/attribute "wikilink")<string>` bagtype_documentdatum;`
`      `[`attribute`](/attribute "wikilink")<string>` bagtype_documentnummer;`
`   }`
`}`

[`container`](/container "wikilink")` ParsedXML := parse_xml(XmlData, scheme);`

[`unit`](/unit "wikilink")<uint32>` gerelateerdeWoonplaats := ParsedXML/bag_LVC_OpenbareRuimte/bag_LVC_gerelateerdeWoonplaats`
`{`
`   `[`attribute`](/attribute "wikilink")<string>`                 identificatie      := bag_LVC_identificatie;`
`   `[`attribute`](/attribute "wikilink")<gerelateerdeWoonplaats>` openbareruimte_rel := value(Parent_rel, ParsedXML/bag_LVC_OpenbareRuimte);`
` }`

*This example parses two OpenbareRuimte files from the
[BAG](/Basis_Registratie_Adressen_en_Gebouwen,_BAG "wikilink") into a
set of [attributes](/attribute "wikilink") for
[GeoDMS](/GeoDMS "wikilink") [domain units](/domain_unit "wikilink").*