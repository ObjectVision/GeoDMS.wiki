---
title: Select ... From ... Order By...
permalink: /Select_..._From_..._Order_By.../
---

The *Select ... From ... Order By* [DML](/DML "wikilink") statement is
used to select one or more [attributes](/attribute "wikilink") from a
table with an [By
Clause](https://en.wikipedia.org/wiki/Order_by%7COrder) (sort
criterium).

## single attribute ordering

Assume the following SQL Statement:

`Select `**`Street`**`, Number, Zipcode, Town `**`From`**` Appartment `**`Order`` ``By`**` ZipCode`

This statement can be applied on our [relation
model](/Relational_model_versus_Semantic_arrays "wikilink"), resulting
in the following data:

[<File:Relation> select from order
by1.png](/File:Relation_select_from_order_by1.png "wikilink")

The [GeoDMS](/GeoDMS "wikilink") works with semantic arrays, in which
the sequence of elements matter. Therefore, for a SQL Statement with an
Order By clause, in the [GeoDMS](/GeoDMS "wikilink") a new [domain
unit](/domain_unit "wikilink") needs to be configured. The new [domain
unit](/domain_unit "wikilink") has the same cardinality as the source
domain and is often configured with the [range](/range "wikilink")
function (see the example).

For the source domain an index [attribute](/attribute "wikilink") need
to be configured with the [index](/index "wikilink") function, with the
[attribute](/attribute "wikilink") to be sorted as
[argument](/argument "wikilink"). In the example the index
[attribute](/attribute "wikilink") is called ZipOrderAtt and results in
the [index numbers](/index_numbers "wikilink") of the source \[domain
unit\|domain\] in the sorted order of the ZipCodes.

The index [attribute](/attribute "wikilink") is used in the lookup
functions for each requested [attribute](/attribute "wikilink") to get
the elements in the new order. The [lookup](/lookup "wikilink") results
have the same [domain](/domain_unit "wikilink") as the source domain,
with the [union_data](/union_data "wikilink") function the data is
converted to the new [domain](/domain_unit "wikilink") (ZipOrder).

[GeoDMS](/GeoDMS "wikilink") configuration (the Appartment domain unit
is configured in a src container):

[`attribute`](/attribute "wikilink")<src/Appartment>` ZipOrderAtt (src/Appartment) := index(src/Appartment/ZipCode);`

[`unit`](/unit "wikilink")<uint32>` ZipOrder := range(uint32,0,#src/Appartment)`
`{`
`   `[`attribute`](/attribute "wikilink")<string>` Street  := union_data(., src/Appartment/Street[ZipOrderAtt]);`
`   `[`attribute`](/attribute "wikilink")<uint32>` Number  := union_data(., src/Appartment/Number[ZipOrderAtt]);`
`   `[`attribute`](/attribute "wikilink")<string>` ZipCode := union_data(., src/Appartment/ZipCode[ZipOrderAtt]);`
`   `[`attribute`](/attribute "wikilink")<string>` Town    := union_data(., src/Appartment/Town[ZipOrderAtt]);`
`}`

The resulting domain is sorted by ZipCode. For elements with the same
ZipCode, the order in the source domain is maintained.

## multiple attributes ordering

Assume the following SQL Statement:

**`Select`**` Street, Number, Zipcode, Town `**`From`**` Appartment `**`Order`` ``By`**` ZipCode, Number`

The [GeoDMS](/GeoDMS "wikilink") configuration is similar to the single
[attribute](/attribute "wikilink") ordering example, with one exception.
The [index](/index "wikilink") function in the
[GeoDMS](/GeoDMS "wikilink") does not support multiple
[arguments](/argument "wikilink"). Therefore concatenate the ZipCode and
Number [attributes](/attribute "wikilink") as strings, see the example:

[`attribute`](/attribute "wikilink")<src/Appartment>` ZipNumberOrderAtt (src/Appartment) := index(src/Appartment/ZipCode + '_' + string(src/Appartment/Number));`

This ZipNumberOrderAtt [attribute](/attribute "wikilink") can now be
used in the [lookup](/lookup "wikilink") functions in the same way as
the ZipOrderAtt in the single [attribute](/attribute "wikilink")
ordering example.