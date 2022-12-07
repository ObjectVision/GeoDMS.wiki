---
title: Select ... From ..., ...
permalink: /Select_..._From_...,_.../
---

[Cross joins](https://en.wikipedia.org/wiki/Join_(SQL)#Cross_join)
combine data from multiple tables/views in a new view with the Cartesian
Product of the tables/views mentioned in the FROM part.

A cross join can be defined as an Inner join without join condition. The
following SQL Statement will make the Cartesian Product of the Apartment
and Building tables.

**`Select`**` Apartment.Id, Apartment.Street, Apartment.Number, Apartment.ZipCode, Apartment.Town, Building.ConstructionYear, Building.Footprint `
**`From`**` Apartment, Building `

resulting in the following data:

[<File:Relation> join
cross.png](/File:Relation_join_cross.png "wikilink")

The first 5 [attributes](/attribute "wikilink") result from the
Apartment table, the last 2 [attributes](/attribute "wikilink") from the
Building table.

## GeoDMS

The resulting domain unit in the [GeoDMS](/GeoDMS "wikilink") of an
cross join SQL statement can be configured with the combine function,
see the example:

*Example*

` `[`unit`](/unit "wikilink")<uint32>` CartesianProduct := combine(src/Appartment,src/Building)`
` {`
`   `[`attribute`](/attribute "wikilink")<string>` AppartmentId  := src/Appartment/Id[nr_1];`
`   `[`attribute`](/attribute "wikilink")<string>` Street        := src/Appartment/Street[nr_1];`
`   `[`attribute`](/attribute "wikilink")<uint32>` Number        := src/Appartment/Number[nr_1];`
`   `[`attribute`](/attribute "wikilink")<string>` ZipCode       := src/Appartment/ZipCode[nr_1];`
`   `[`attribute`](/attribute "wikilink")<string>` Town          := src/Appartment/Town[nr_1];`

`   `[`attribute`](/attribute "wikilink")<units/Year>` ConstructionYear := src/Building/ConstructionYear[nr_2];`
`   `[`attribute`](/attribute "wikilink")<units/m2>`   Footprint        := src/Building/Footprint[nr_2];`
`}`