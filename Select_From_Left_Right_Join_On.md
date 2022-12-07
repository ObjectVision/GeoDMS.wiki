---
title: Select_From_Left_Right_Join_On
permalink: /Select_From_Left_Right_Join_On/
---

Joins relate tables/views to combine data from multiple tables/views in
a new view, based on a [JOIN
condition](https://en.wikipedia.org/wiki/Join_(SQL)).

A typical left join in our [relation
model](/Relational_model_versus_Semantic_arrays "wikilink") would be to
relate ZipCode information to Appartments. Therefor we first introduce a
new table with ZipCode information:

[<File:Relation> left join.png](/File:Relation_left_join.png "wikilink")

The following SQL Statement relates the ZipCode information to all
Appartments:

**`Select`**` Appartment.Id, Appartment.Street, Appartment.Number, Appartment.ZipCode, Appartment.Town, ZipCode.AverageTemperature`
**`From`**` Appartment `
**`Left`**` Join ZipCode `**`ON`**` Appartment.ZipCode = ZipCode.ZipCode`

resulting in the following data:

[<File:Relation> left join
results.png](/File:Relation_left_join_results.png "wikilink")

The first 5 attributes result from the Appartment table, the last
attribute from the ZipCode table.

The resulting data is of the same domain as the Appartments table. In
here the left join differs from the inner join. If an inner join was
used, the last two rows (with the null values for average temperature)
would not be part of the result.

Left/right joins are usually used to relate data to a defined domain
with null values if the relating data is missing for the requested
entries.

## GeoDMS

As left joins are mostly used to relate data to existing domains, there
is usually no need to configure new domain units. The following example
show how to configure the left join SQL Statement in GeoDMS syntax:

[`unit`](/unit "wikilink")<uint32>` resultdomain := src/Appartment`
`{`
`   `[`attribute`](/attribute "wikilink")<string>` AppartmentId       := src/Appartment/Id;`
`   `[`attribute`](/attribute "wikilink")<string>` Street             := src/Appartment/Street;`
`   `[`attribute`](/attribute "wikilink")<uint32>` Number             := src/Appartment/Number;`
`   `[`attribute`](/attribute "wikilink")<string>` ZipCode            := src/Appartment/ZipCode;`
`   `[`attribute`](/attribute "wikilink")<string>` AverageTemperature := rjoin(ZipCode, src/PC6/ZipCode, src/PC6/AverageTemperature);`
`}`

The [rjoin](/rjoin "wikilink") function is used to relate
[attributes](/attribute "wikilink") of the two
[domains](/domain_unit "wikilink"): Appartment and PC6.

## difference

The results differ between the left join SQL Statement and the
[GeoDMS](/GeoDMS "wikilink") [rjoin](/rjoin "wikilink") function in case
the ZipCode [attribute](/attribute "wikilink") in the ZipCode table
would nog be unique. In that case the resulting dataset of the SQL
Statement would not be of the same [domain](/domain_unit "wikilink") as
the Apartment table, but would contain more records with each
combination of matching ZipCodes in both tables. This can result in
records explosion and is often not desired, but can still be derived
within the [GeoDMS](/GeoDMS "wikilink") by configuring a new [domain
unit](/domain_unit "wikilink") first (see example II on the Inner Join
page)

The [rjoin](/rjoin "wikilink") function in the
[GeoDMS](/GeoDMS "wikilink") will always result in an
[attribute](/attribute "wikilink") for the configured
[domain](/Domain_unit "wikilink"). If the ZipCode
[attribute](/attribute "wikilink") in the ZipCode table would not be
unique, the [rjoin](/rjoin "wikilink") function will result in the
AverageTemperature of the first matching ZipCode.