---
title: Select ... From ... Inner Join .... On ...
permalink: /Select_..._From_..._Inner_Join_...._On_.../
---

Joins relate tables/views to combine data from multiple tables/views in
a new view, based on a [JOIN](https://en.wikipedia.org/wiki/Join_(SQL))
condition. A typical [inner
join](https://en.wikipedia.org/wiki/Join_(SQL)#Inner_join) in our
[relation model](/Relational_model_versus_Semantic_arrays "wikilink")
would be to relate building information to the appartments that are
related to these buildings, see the following SQL statement:

**`Select`**` Appartment.Id, Appartment.Street, Appartment.Number, Appartment.ZipCode, Appartment.Town, Building.ConstructionYear, Building.Footprint`
**`From`**`  Building `
**`Inner`` ``Join`**` (Appartment Inner Join AppartmentBuildingRelation `**`On`**` Appartment.Id = AppartmentBuildingRelation.AppartmentId) `
**`On`**` Building.Id = AppartmentBuildingRelation.BuildingId;`

resulting in the following data:

[<File:Relation> join 1.png](/File:Relation_join_1.png "wikilink")

The first 5 [attributes](/attribute "wikilink") result from the
Appartment table, the last 2 attributes from the Building table. The
AppartmentBuildingRelation table is used to relate the tables in the
Join condition.

The resulting view has the same number of rows as the
AppartmentBuildingRelation table (as the combination of the
AppartmentId/BuildingId in this table is unique).

## GeoDMS

A relation in the relational model is defined as a subset of the
Cartesian product of n domains. The result of the inner join is a
relation and therefore also such a subset. The resulting [domain
unit](/domain_unit "wikilink") the [GeoDMS](/GeoDMS "wikilink") of an
[inner join](https://en.wikipedia.org/wiki/Join_(SQL)#Inner_join) SQL
statement can be configured with the [combine](/combine "wikilink")
function (to create the Cartesian product) and the
[subset](/subset "wikilink") (to make the relevant subset), see example
2.

In this case the subset domain is already configured in the
[GeoDMS](/GeoDMS "wikilink"). As mentioned, the resulting view from the
inner join has the same number of rows and sequence as the
AppartmentBuildingRelation table. Therefor the
AppartmentBuildingRelation [domain unit](/domain_unit "wikilink") is the
domain of the result, see example 1.

Example 1, resulting [domain unit](/domain_unit "wikilink") already
configured (the AppartmentBuildingRelation domain unit is configured in
a src container)

[`unit`](/unit "wikilink")<uint32>` resultdomain := src/AppartmentBuildingRelation`
`{`
`  `[`attribute`](/attribute "wikilink")<string>` AppartmentId := src/AppartmentBuildingRelation/AppartmentId;`
`  `[`attribute`](/attribute "wikilink")<string>` BuildingId   := src/AppartmentBuildingRelation/BuildingId;`
`  `[`attribute`](/attribute "wikilink")<string>` Street       := rjoin(AppartmentId, src/Appartment/id, src/Appartment/Street);`
`  `[`attribute`](/attribute "wikilink")<uint32>` Number       := rjoin(AppartmentId, src/Appartment/id, src/Appartment/Number);`
`  `[`attribute`](/attribute "wikilink")<string>` ZipCode      := rjoin(AppartmentId, src/Appartment/id, src/Appartment/ZipCode);`
`  `[`attribute`](/attribute "wikilink")<string>` Town         := rjoin(AppartmentId, src/Appartment/id, src/Appartment/Town);`

`  `[`attribute`](/attribute "wikilink")<units/Year>` ConstructionYear := rjoin(BuildingId, src/Building/id, src/Building/ConstructionYear); `
`  `[`attribute`](/attribute "wikilink")<units/m2>`   Footprint        := rjoin(BuildingId, src/Building/id, src/Building/Footprint);`
`}`

The [rjoin](/rjoin "wikilink") function is used to relate
[attributes](/attribute "wikilink") of two domains, Appartments and
Building, using a third domain: AppartmentBuildingRelation.

Example 2, resulting [domain unit](/domain_unit "wikilink") is
configured with [combine](/combine "wikilink") and
[subset](/subset "wikilink") function

[`unit`](/unit "wikilink")<uint32>` CartesianProduct := combine(src/Appartment,src/Building)`
`{`
`   `[`attribute`](/attribute "wikilink")<string>` AppartmentId  := src/Appartment/id[nr_1];`
`   `[`attribute`](/attribute "wikilink")<string>` BuildingId    := src/Building/id[nr_2];`
`   `[`attribute`](/attribute "wikilink")<bool>`   JoinCondition := `
`      isDefined(`
`         rlookup(`
`            AppartmentId + '_' + BuildingId`
`            ,  src/AppartmentBuildingRelation/AppartmentId + '_' + `
`               src/AppartmentBuildingRelation/BuildingId`
`        )`
`    );`
`}`
[`unit`](/unit "wikilink")<uint32>` ResultDomain := subset(CartesianProduct/JoinCondition)`
`{`
`   `[`attribute`](/attribute "wikilink")<string>` AppartmentId := CartesianProduct/AppartmentId[nr_OrgEntity];`
`   `[`attribute`](/attribute "wikilink")<string>` BuildingId   := CartesianProduct/BuildingId[nr_OrgEntity];`
`   `[`attribute`](/attribute "wikilink")<string>` Street       := rjoin(AppartmentId, src/Appartment/id, src/Appartment/Street);`
`   `[`attribute`](/attribute "wikilink")<uint32>` Number       := rjoin(AppartmentId, src/Appartment/id, src/Appartment/Number);`
`   `[`attribute`](/attribute "wikilink")<string>` ZipCode      := rjoin(AppartmentId, src/Appartment/id, src/Appartment/ZipCode);`
`   `[`attribute`](/attribute "wikilink")<string>` Town         := rjoin(AppartmentId, src/Appartment/id, src/Appartment/Town);`

`   `[`attribute`](/attribute "wikilink")<units/Year>` ConstructionYear := rjoin(BuildingId, src/Building/id, src/Building/ConstructionYear); `
`   `[`attribute`](/attribute "wikilink")<units/m2>`   Footprint        := rjoin(BuildingId, src/Building/id, src/Building/Footprint);`
`}`