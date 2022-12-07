---
title: Distinct
permalink: /Distinct/
---

The *Select Distinct ... From ...* [DML](/DML "wikilink") statement is
used to select unique occurrences of one or more
[attributes](/attribute "wikilink") from a table.

## single attribute selection

Assume the following SQL Statement:

**`Select`**` `**`Distinct`**` Town `**`From`**` Appartment`

This statement can be applied on our [relation
model](http://wiki.objectvision.nl/index.php/Relational_model_versus_Semantic_arrays),
resulting in the following data:

[link=Special:FilePath/Relation_select_distinct_from.png](/File:Relation_select_distinct_from.png "wikilink")

For a SQL Distinct statement in the GeoDMS a new [domain
unit](/domain_unit "wikilink") needs to be configured with the
[unique](/unique "wikilink") function. This function generates a
[subitem](/subitem "wikilink") called Values, containing the unique
occurrences of it's [argument](/argument "wikilink"), in alphabetic
order.

[GeoDMS](/GeoDMS "wikilink") configuration (the Appartment [domain
unit](/domain_unit "wikilink") is configured in a src container):

[`unit`](/unit "wikilink")<uint32>` Town := unique(src/Appartment/Town);   `

## multiple attributes selection

Assume the following SQL Statement:

**`Select`**` `**`Distinct`**` Town, ZipCode `**`From`**` Appartment`

The [GeoDMS](/GeoDMS "wikilink") [unique](/unique "wikilink") function
does not support multiple [arguments](/argument "wikilink"). Therefore
concatenate the Town and ZipCode [attributes](/attribute "wikilink"),
see the example:

[`unit`](/unit "wikilink")<uint32>` TownZipCode := unique(src/Appartment/Town + '_' + src/Appartment/ZipCode);`