---
title: Select ... From ... Group By ...
permalink: /Select_..._From_..._Group_By_.../
---

The *Select ... From ... Group By* [DML](/DML "wikilink") statement is
used to aggregate fields to a new [domain
unit](/domain_unit "wikilink").

Assume the following SQL Statement:

**`Select`**` Town, `**`Sum`**`(Surface) `**`AS`**` TownSurface `**`FROM`**` Appartment `**`GROUP`` ``BY`**` Town`

This statement can be applied on our [relation
model](/Relational_model_versus_Semantic_arrays "wikilink"), resulting
in the following data:

[<File:Relation> select from group
by.png](/File:Relation_select_from_group_by.png "wikilink")

In the [GeoDMS](/GeoDMS "wikilink") the aggregated
[domain](/domain_unit "wikilink") first needs to be configured. It can
consist of a set of known defined values (e.g. all months of the year or
all cities in the region, 1) or be derived from the data (2).

`1. `[`unit`](/unit "wikilink")<uint32>` DefinedTownDomain: nrofrows = 3`
`   {`
`      `[`attribute`](/attribute "wikilink")<string>` values: ['BTown','AVillage','CCity'];`
`   }`
`2. `[`unit`](/unit "wikilink")<uint32>` DerivedTownDomain := unique(src/Appartment/Town);`

In this article the DefinedTownDomain will be used as aggregated unit.

To aggregate fields from the source (Appartment) domain towards the
aggregated (DefinedTownDomain) domain, a
[relation](/relation "wikilink") is needed between these two domains. In
the [GeoDMS](/GeoDMS "wikilink") such a
[relation](/relation "wikilink"), also called a
[partitioning](/partitioning "wikilink"), needs to consist of the [index
numbers](/index_numbers "wikilink") of the aggregated
[domain](/domain_unit "wikilink"), for each entry in the source domain.

[Relations](/relation "wikilink") are often made with the
[rlookup](/rlookup "wikilink") function. This function relates an
[attribute](/attribute "wikilink") in the source
[domain](/domain_unit "wikilink") (in our example the
[attribute](/attribute "wikilink"): Town) to the values in the
aggregated [domain](/domain_unit "wikilink") and results in the [index
numbers](/index_numbers "wikilink") of the aggregated
[domain](/domain_unit "wikilink"):

[`attribute`](/attribute "wikilink")<DefinedTownDomain>` DefinedTownDomain_rel (src/Appartment) := rlookup(src/Appartment/Town, DefinedTownDomain/Values);`

This new [attribute](/attribute "wikilink") has as [values
unit](/values_unit "wikilink") the [index
numbers](/index_numbers "wikilink") of the DefinedTownDomain and as
[domain unit](/domain_unit "wikilink") Appartment. The postfix _rel is
a [naming convention](/Naming_conventions "wikilink") to indicate the
result is a relational [attribute](/attribute "wikilink") that can be
used to aggregate data from the Appartment domain towards the
DefinedTownDomain:

[`attribute`](/attribute "wikilink")<units/m2>` TownSurface (DefinedTownDomain) := sum(src/Appartment/Surface, DefinedTownDomain_rel);`

Resulting in the sum of the surfaces of the apartments per town. In
CCity there are no apartments, so the result for this entry will be
zero.

## geographic relations

For aggregations (GROUP BY Statements) [relations](/relation "wikilink")
are needed. These [relations](/relation "wikilink") can be calculated
with the [rlookup](/rlookup "wikilink") function, if they can be derived
from the source [attributes](/attribute "wikilink").

In Geographic applications the [relation](/relation "wikilink") is not
always available in the source attributes, but can be derived from a
Geographic relation. If the geography of the apartments (points) and of
the towns (polygons) is known, the
[point_in_polygon](/point_in_polygon "wikilink") function can be used to
calculate a similar [relation](/relation "wikilink").

## multiple attributes

Assume the following SQL Statement:

**`Select`**` ZipCode, Town, `**`Sum`**`(Surface) `**`AS`**` TownSurface `**`FROM`**` Appartment `**`GROUP`` ``BY`**` ZipCode, Town`

In the [GeoDMS](/GeoDMS "wikilink"), the [rlookup](/rlookup "wikilink")
and [unique](/unique "wikilink") functions do not support multiple
[attributes](/attribute "wikilink"). Therefore, to configure a SQL Group
BY Statement with multiple Group BY fields, first concatenate these into
one new [attribute](/attribute "wikilink") (see the
[Distinct](/Distinct "wikilink") example) and use this new
[attribute](/attribute "wikilink") in the
[rlookup](/rlookup "wikilink")/[unique](/unique "wikilink") functions.

**`Select`**` ... `**`From`**` ... `**`Where`**` ... `**`Group`` ``By`**` ... `**`Having`**` ... `**`Order`` ``By`**` ...`

More complex Group By Statements in the [GeoDMS](/GeoDMS "wikilink") are
configured in multiple steps (see also Select From Where Order By). Use
the following step order:

1\. Define the **WHERE** Clause with the [subset](/subset "wikilink")
function on the source [domain](/domain_unit "wikilink").

2\. Define the **GROUP BY**
[relation](/relation "wikilink")/[aggregation](/Aggregation_functions "wikilink")
on the [subset](/subset "wikilink") [domain](/domain_unit "wikilink") of
step 1 towards the aggregated [domain](/domain_unit "wikilink") (see
above).

3\. Define the **HAVING** Clause with a [subset](/subset "wikilink") on
the aggregated [domain](/domain_unit "wikilink"). This is done in a
similar way as the WHERE clause selection, only on the aggregated
[domain](/domain_unit "wikilink").

4\. Define the **ORDER BY** Clause on the [subset](/subset "wikilink")
of the aggregated [domain](/domain_unit "wikilink").