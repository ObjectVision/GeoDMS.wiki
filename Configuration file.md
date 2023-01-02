---
title: Configuration file
permalink: /Configuration_file/
---

A configuration file is an [ASCII file](https://nl.wikipedia.org/wiki/ASCII_(tekenset)), used in the
[GeoDMS](/GeoDMS "wikilink") to store logical parts of the modelling
logic.

A configuration file in the [GeoDMS](/GeoDMS "wikilink") always has one
and only one [parent item](/parent_item "wikilink").

Configuration file can include other configuration files by using the
[include](/include "wikilink") statement.

Configuration files can be viewed or edited with a [configuration file
editor](/Configuration_File_Editor "wikilink").

Configuration files always use the
[extension](https://en.wikipedia.org/wiki/Filename_extension): .dms

## contents

In a configuration file can be configured:

-   which [units](/unit "wikilink") are in use
-   which [classifications schemes](/Classification "wikilink") are in
    use
-   which source data is read
-   which calculations are made
-   how data is visaulised with [visualisation
    styles](/Visualisation_Style "wikilink")
-   how data is exported with [export](/export "wikilink") settings


## configuration files

Configuration files are used to store [GeoDMS](/GeoDMS "wikilink")
configurations, but can also contain (small parts) of primary data.

## small data items

For small data items like case [parameters](/parameter "wikilink") or
class boundaries/labels in classifications it is common to store these
values in configuration files, see example:

[`attribute`](/attribute "wikilink")<meter>`  Classes (ClassUnit): `[`DialogType`](/DialogType "wikilink")` = "Classification", [0,200,400,800];`
[`attribute`](/attribute "wikilink")<string>` Label   (ClassUnit): `[`DialogType`](/DialogType "wikilink")` = "LabelText",      ['0 - 200','200 - 400','400 - 800','> 800'];`

Since version 7.199, is it also possible to configure data in such a way
for domains with 0 entries, see next example:

[`unit`](/unit "wikilink")<uint32>` empty_domain : nrofrows = 0 `
`{`
`    `[`attribute`](/attribute "wikilink")<uint32>` int_data            : [ ];`
`    `[`attribute`](/attribute "wikilink")<dpoint>` poly_data_OK (poly) : [ ];`
`}`

Primary data for [data items](/data_item "wikilink") is configured
between square brackets \[ \], comma separated. String values need to be
single quoted. Configure a value for each entry of the [domain
unit](/domain_unit "wikilink").

## tabular data

Configuring [attribute](/attribute "wikilink") values as in the earlier
example is not so user-friendly for tabular data with multiple
[attributes](/attribute "wikilink"). With the following configuration
example, primary data can be stored in a configuration file and be
edited as a table:

[`unit`](/unit "wikilink")<uint32>` supermarket: NrOfRows = 3`
`{`
`    `[`parameter`](/parameter "wikilink")<uint32>` nrAttr := 5;`
`    `[`unit`](/unit "wikilink")<uint32>` elem := range(uint32, 0, nrAttr *#supermarkt) // domain of all cells in a table`
`    {`
`        `[`attribute`](/attribute "wikilink")<string>` values: [ `
`        `<span style="color:#008800">`// 'name'      ,'street'           ,'housenr' ,'zipcode'  ,'place'`</span>
`           'Plusmarkt' ,'Amerikaplein'     , '2'      ,'6269DA'   ,'Margraten',`
`          ,'Lidl'      ,'Wilhelminastraat' ,'63'      ,'6245AV'   ,'Eijsden',`
`          ,'Spar'      ,'Dalestraat'       ,'23'      ,'6262NP'   ,'Banholt'`
`        ];`
`    }`
`    `[`attribute`](/attribute "wikilink")`<.> id := id(.);`

`    `[`attribute`](/attribute "wikilink")<string>` name    := elem/values[value(id * nrAttr + 0, elem)];`
`    `[`attribute`](/attribute "wikilink")<string>` street  := elem/values[value(id * nrAttr + 1, elem)];`
`    `[`attribute`](/attribute "wikilink")<uint32>` housenr := uint32(elem/values[value(id * nrAttr + 2, elem)]);`
`    `[`attribute`](/attribute "wikilink")<string>` zipcode := elem/values[value(id * nrAttr + 3, elem)];`
`    `[`attribute`](/attribute "wikilink")<string>` place   := elem/values[value(id * nrAttr + 4, elem)];`
`   }`
`}`

In this example the primary data is configured for the
supermarket/elem/values data item. The values are presented and can be
edited as a table. All data values are configured as string values.

The trick here is that the data is not configured per
[attribute](/attribute "wikilink") but for a new
[domain](/domain_unit "wikilink") (elem), which is the
[domain](/domain_unit "wikilink") of all cells in a table. This elem
[domain](/domain_unit "wikilink") can be formatted in a tabular way (see
example). Later on the correct values per
[attribute](/attribute "wikilink") are selected from the elem
[domain](/domain_unit "wikilink"), with [lookup](/lookup "wikilink")
functions. [Conversion](/Conversion_functions "wikilink") functions are
used to convert the original string values to their requested [value
type](/value_type "wikilink").