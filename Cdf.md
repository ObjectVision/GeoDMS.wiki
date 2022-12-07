---
title: Cdf
permalink: /Cdf/
---

A cdf [property](/property "wikilink") is used to configure a
[classification scheme](/classification "wikilink") for a [values
unit](/values_unit "wikilink") or [data item](/data_item "wikilink").

*Example*

[`unit`](/unit "wikilink")<float32>` meter := baseunit('m', float32)`
`,   cdf   = "Classifications/m_4K/ClassBreaks";`

cdf [properties](/property "wikilink") can be configured to both [values
units](/values_unit "wikilink") and [data items](/data_item "wikilink"):

1.  If configured to a [values unit](/values_unit "wikilink"), all [data
    items](/data_item "wikilink") with this [values
    unit](/values_unit "wikilink") will use the
    [classification](/classification "wikilink") (by default) in map and
    graph views.
2.  If a cdf [property](/property "wikilink") is configured to a [data
    item](/data_item "wikilink"), it is used in a graph or map view of
    this [data item](/data_item "wikilink") and overrules a cdf property
    configured to the [values unit](/values_unit "wikilink") of the
    [data item](/data_item "wikilink").

The cdf property always needs to refer to the ClassBreaks item of a
[Classification](/Classification "wikilink") scheme.