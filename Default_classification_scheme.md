---
title: Default classification scheme
permalink: /Default_classification_scheme/
---

The **[cdf](/cdf "wikilink")** [property](/property "wikilink") is used
to configure a default [classification
scheme](/Classification "wikilink") for a [values
unit](/values_unit "wikilink").

Refer the cdf property to the [data item](/data_item "wikilink") with
the class breaks of a classification. The [values
unit](/values_unit "wikilink") of this [data
item](/data_item "wikilink") need to be the same as the [values
unit](/values_unit "wikilink") for which the cdf property is configured.

If a default [classification scheme](/Classification "wikilink") is
configured for a [values unit](/values_unit "wikilink"), it is by
default applied in the Map view of the [GeoDMS
GUI](/GeoDMS_GUI "wikilink") for each [data item](/data_item "wikilink")
with this [values unit](/values_unit "wikilink").

The default classification can be overruled for a [data
item](/data_item "wikilink"), by configuring the cdf property for the
[data item](/data_item "wikilink") for which the [classification
scheme](/Classification "wikilink") needs to be overruled.

## example

[`unit`](/unit "wikilink")<uint32>` meter := `[`BaseUnit`](/BaseUnit "wikilink")`('Meter',float32)`
`, cdf  = "m_dist/ClassBreaks";`

[`unit`](/unit "wikilink")<uint8>` m_dist: nrofrows = 3`
`{`
`   `[`attribute`](/attribute "wikilink")<meter>` ClassBreaks: DialogType = "Classification",`
`      [   0, 1000, 2500];`
`   `[`attribute`](/attribute "wikilink")<uint32>` BrushColor:  DialogType = "BrushColor",`
`      [rgb(  0,192,  0),rgb( 51,205,  0),rgb(102,217,  0)];`
`   `[`attribute`](/attribute "wikilink")<string>` Label: DialogType = "LabelText",`
`      ['0 .. 1 km','1 .. 2 km',,'>=2.5 km'];`
`}`