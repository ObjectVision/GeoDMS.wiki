---
title: Attribute
permalink: /Attribute/
---

Attributes are [data items](/data_item "wikilink") referring to [arrays
of data values](https://en.wikipedia.org/wiki/Array_data_structure).
Conceptually attributes are characteristics of an
[entity](https://en.wiktionary.org/wiki/entity), think about a column in
a table.

In the [GeoDMS](/GeoDMS "wikilink") this means that each attribute
belongs to such a table, the so-called [domain
unit](/domain_unit "wikilink").

## syntax

\- Start with the keyword: **attribute**

\- Configure between the less than (\<) and greater than (>) characters
it's [values unit](/values_unit "wikilink").

\- Next configure the [name](/tree_item_name "wikilink") of the
parameter.

\- Configure between normal brackets it's [domain
unit](/domain_unit "wikilink").

\- For attributes often configured [expressions](/expression "wikilink")
are configured but also other [properties](/property "wikilink") can be
configured.

\- To finalize the definition of an item, configure a [semicolon
(;)](https://en.wikipedia.org/wiki/Semicolon) character.

## example

`attribute`<hectare>` building (grid_500m)  := residential `[`+`](/add "wikilink")` utility;`

The example configures an attribute called building. The values are
expressed in hectares, so hectare is configured as [values
unit](/values_unit "wikilink").

The [domain unit](/domain_unit "wikilink") for this attribute is
grid_500m, defining a grid with cells of 500 \* 500 meter.

The attribute results are calculated with an
[expression](/expression "wikilink"), buildings is defined as the sum of
residential and utility.