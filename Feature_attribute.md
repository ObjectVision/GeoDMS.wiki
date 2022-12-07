---
title: Feature attribute
permalink: /Feature_attribute/
---

A feature [attribute](/attribute "wikilink") is a an
[attribute](/attribute "wikilink") referring to a
[geographic](/geography "wikilink") location. It refers to one or a
sequence of coordinates.

Feature attributes are in use for [vector
data](/vector_data "wikilink"), referring to [point](/point "wikilink"),
[arc](/arc "wikilink") or [polygon](/polygon "wikilink") geometries.

For feature attributes it is advised to use the name:
[geometry](/geometry "wikilink"). If another name is used, the feature
attribute need to be configured for the vector [domain
unit](/domain_unit "wikilink") with the following syntax:

[`unit`](/unit "wikilink")<uint32>` house`
`: `[`DialogType`](/DialogType "wikilink")` = "`**`map`**`"`
`, `[`DialogData`](/DialogData "wikilink")` = "`**`location`**`"`
`{ `
`   `[`attribute`](/attribute "wikilink")<point_rd>` location; `
`} `

In this example the name location is used as feature attribute. As this
is not the default name [geometry](/geometry "wikilink"), the
configuration with the [DialogType](/DialogType "wikilink") and
[DialogData](/DialogData "wikilink") properties is necessary.

The [value type](/value_type "wikilink") of a feature attribute is a
[value type](/value_type "wikilink") from the PointGroup.

If the feature attribute is called (G)(g)eometry, the properties:
[DialogType](/DialogType "wikilink") and
[DialogData](/DialogData "wikilink") do not have to be configured (since
version 7.206).

## composition type

The [composition](/composition "wikilink") type is

-   not configured for [point](/point "wikilink") data items and
-   [arc](/arc "wikilink") or [polygon](/polygon "wikilink") for these
    types.