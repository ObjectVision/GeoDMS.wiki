---
title: Select ... From ...
permalink: /Select_..._From_.../
---

The basic *Select ... From ...* [DML](/DML "wikilink") statement is used
to select one or more attributes from a table. Assume the following SQL
Statement:

**`Select`**` Street, Number, Zipcode, Town `**`From`**` Appartment`

This statement can be applied on our relation model, resulting in the
following data:

[<File:Relation> select
from.png](/File:Relation_select_from.png "wikilink")

For such a SQL statement, in the [GeoDMS](/GeoDMS "wikilink") no new
[domain unit](/domain_unit "wikilink") needs to be configured. The
source domain is identical to the domain of the result. The SQL
statement can be configured in the [GeoDMS](/GeoDMS "wikilink") in two
ways (the Appartment [domain unit](/domain_unit "wikilink") is
configured in a src container):

*example 1:*

[`container`](/container "wikilink")` result`
`{`
`   `[`attribute`](/attribute "wikilink")<string>` Street  (src/Appartment) := src/Appartment/Street;`
`   `[`attribute`](/attribute "wikilink")<uint32>` Number  (src/Appartment) := src/Appartment/Number;`
`   `[`attribute`](/attribute "wikilink")<string>` ZipCode (src/Appartment) := src/Appartment/ZipCode;`
`   `[`attribute`](/attribute "wikilink")<string>` Town    (src/Appartment) := src/Appartment/Town;`
`}`

*example 2:*

[`unit`](/unit "wikilink")<uint32>` resultdomain := src/Appartment`
`{`
`   `[`attribute`](/attribute "wikilink")<string>` Street  := src/Appartment/Street;`
`   `[`attribute`](/attribute "wikilink")<uint32>` Number  := src/Appartment/Number;`
`   `[`attribute`](/attribute "wikilink")<string>` ZipCode := src/Appartment/ZipCode;`
`   `[`attribute`](/attribute "wikilink")<string>` Town    := src/Appartment/Town;`
` }`

In the first example a result container is configured. The
[subitems](/subitem "wikilink") are the fields to be selected. As the
resulting items are identical to the source items, the simple equal to
(=) operator is used in the [expressions](/expression "wikilink"). The
[domain units](/domain_unit "wikilink") of the resulting items are not
their parent items, therefore they need to be configured explicitly.

in the second example first a resultdomain [domain
unit](/domain_unit "wikilink") is configured, equal to the source domain
(src/Appartment). The same [subitems](/subitem "wikilink") are now
configured, but as their parent items are now a
[domain](/domain_unit "wikilink") equal to the src domain, the [domain
units](/domain_unit "wikilink") do not have to be configured explicitly.
This second approach is advisable if multiple
[subitems](/subitem "wikilink") are requested.

## Select \* From ...

In SQL an \* asterisk is used to refer to all fields of a table. In the
GeoDMS attributes with the same [domain unit](/domain_unit "wikilink")
can be configured at different locations in the configuration. The
meaning of an \* asterisk is less clear and therefore not used in the
[GeoDMS](/GeoDMS "wikilink").

With the
[Subitem_PropValues](/SubItem_PropValues "wikilink")/[Inherited_PropValues](/Inherited_PropValues "wikilink")/[SubTree_PropValues](/SubTree_PropValues "wikilink")
it is possible to make a list of all (full) names of data items with the
same domain unit in a container, branche or whole configuration. With a
[for_each](/for_each "wikilink") expression such a list can be used to
select all these items.