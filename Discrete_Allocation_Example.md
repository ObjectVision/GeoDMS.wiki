---
title: Discrete Allocation Example
permalink: /Discrete_Allocation_Example/
---

[Configuration examples](/Configuration_examples "wikilink") Discrete
Allocation

## introduction

The discrete [allocation](/Allocation "wikilink") is used to allocate
[land use types](/Land_Use_Types "wikilink") to [grid](/Grid "wikilink")
cells with the [discrete_alloc](/Allocation_functions "wikilink")
function.

The example presents how to configure all
[arguments](/argument "wikilink") and the function itself.

## example

[`container`](/container "wikilink")` allocation`
`{`
`  `[`unit`](/unit "wikilink")<fpoint>` TestCoords: Range = "[{300000, 0}, {625000, 280000})";`

`  `[`unit`](/unit "wikilink")<spoint>` DomainGrid := range(`
`        gridset(TestCoords, point(  -500f, 500f, TestCoords), point(625000f, 10000f, TestCoords), spoint)`
`      , point(0s, 0s)`
`      , point(6s, 6s)`
`    )`
`    ,   `[`DialogType`](/DialogType "wikilink")` = "Map";`
`  `
`  `[`container`](/container "wikilink")` source`
`  {`
`     `[`unit`](/unit "wikilink")<int32>` EurM2:  `[`range`](/range "wikilink")`      = "[0, 20)";`
`     `[`unit`](/unit "wikilink")<uint8>` lu_type: `[`nrofrows`](/NrofRows "wikilink")` = 3`
`     {`
`        `[`attribute`](/attribute "wikilink")<string>`  Name:           ['Living', 'Working', 'Nature'];`
`        `[`attribute`](/attribute "wikilink")<string>`  PartioningName: ['Living', 'Working', 'Nature'];`
`        `[`attribute`](/attribute "wikilink")<lu_type>` partioning    := id(lu_type);`
`      }`
`      `[`attribute`](/attribute "wikilink")<lu_type>` landuse (DomainGrid):`
`      [`
`       2, 2, 2, 1, null, null,`
`       2, 2, 0, 0, null, 1,`
`       2, 0, 0, 1,    1, 1,`
`       2, 0, 0, 0,    1, 1,`
`       2, 0, 0, 1, null, 1,`
`       2, 2, 2, 2,    2, 2`
`      ];`
`      `[`container`](/container "wikilink")` Suitability`
`      {`
`         `[`attribute`](/attribute "wikilink")<EurM2>` Living (DomainGrid): `
`         [`
`          1,  2,  5, 4,  3, -1,`
`          2,  5,  8, 9,  7, 3,`
`          4, 10, 12,13, 12, 6,`
`          5, 11, 13,14, 12, 6,`
`          4,  9,  9, 5,  3, 2,`
`          2,  2,  4, 3,  1, 1`
`         ];`
`         `[`attribute`](/attribute "wikilink")<EurM2>` Working (DomainGrid):`
`         [`
`          1, 1, 2, 3,  4, -6,`
`          2, 3, 4, 6,  8,  9,`
`          2, 4, 9,11, 12, 10,`
`          1, 3, 5, 9, 10,  6,`
`          2, 4, 5, 5,  3,  2,`
`          1, 1, 2, 1,  1,  1`
`         ];`
`         `[`attribute`](/attribute "wikilink")<EurM2>` Nature (DomainGrid):`
`         [`
`          3, 3, 3, 2, 2, -2,`
`          3, 3, 2, 2, 2, 2,`
`          3, 2, 1, 1, 1, 1,`
`          3, 2, 1, 1 ,1, 2,`
`          3, 3, 2, 1, 2, 2,`
`          3, 3, 3, 3, 3, 3`
`         ];`
`      }`
`      `[`container`](/container "wikilink")` regMaps`
`      {`
`         `[`unit`](/unit "wikilink")<uint8>` p1: `[`nrofrows`](/NrofRows "wikilink")` = 1;`
`         `[`unit`](/unit "wikilink")<uint8>` p2: `[`nrofrows`](/NrofRows "wikilink")` = 2;`

`         `[`attribute`](/attribute "wikilink")<p1>` p1Map (DomainGrid) := const(0, DomainGrid, p1);`
`         `[`attribute`](/attribute "wikilink")<p2>` p2Map (DomainGrid) := pointRow(id(DomainGrid)) < 4s ? 0[p2] : 1[p2];`
`      }`
`      `[`container`](/container "wikilink")` claim_sources`
`      {`
`         `[`unit`](/unit "wikilink")<float32>` Meter := BaseUnit('m', float32);`
`         `[`unit`](/unit "wikilink")<float32>` Ha    := 10000.0 * Meter * Meter;`

`         `[`container`](/container "wikilink")` p1`
`         {`
`            `[`attribute`](/attribute "wikilink")<Ha>` Nature_min (regMaps/p1): [12];`
`            `[`attribute`](/attribute "wikilink")<Ha>` Nature_max (regMaps/p1): [20];`
`            `[`attribute`](/attribute "wikilink")<Ha>` Living_min (regMaps/p1):  [5];`
`            `[`attribute`](/attribute "wikilink")<Ha>` Living_max (regMaps/p1):  [9];`
`         }`
`         `[`container`](/container "wikilink")` p2`
`         {`
`            `[`attribute`](/attribute "wikilink")<Ha>` Working_min (regMaps/p2):  [6,2];`
`            `[`attribute`](/attribute "wikilink")<Ha>` Working_max (regMaps/p2): [10,4];`
`         }`
`      }`
`      `[`parameter`](/parameter "wikilink")<float32>` nrHaPerCel := 1[claim_sources/Ha];`
`      `[`container`](/container "wikilink")` claims_min`
`      {`
`         `[`attribute`](/attribute "wikilink")<uint32>` Living  (regMaps/p1) := uint32(claim_sources/p1/Living_min  / nrHaPerCel);`
`         `[`attribute`](/attribute "wikilink")<uint32>` Working (regMaps/p2) := uint32(claim_sources/p2/Working_min / nrHaPerCel);`
`         `[`attribute`](/attribute "wikilink")<uint32>` Nature  (regMaps/p1) := uint32(claim_sources/p1/Nature_min  / nrHaPerCel);`
`      }`
`      `[`container`](/container "wikilink")` claims_max`
`      {`
`         `[`attribute`](/attribute "wikilink")<uint32>` Living  (regMaps/p1) := uint32(claim_sources/p1/Living_max  / nrHaPerCel);`
`         `[`attribute`](/attribute "wikilink")<uint32>` Working (regMaps/p2) := uint32(claim_sources/p2/Working_max / nrHaPerCel);`
`         `[`attribute`](/attribute "wikilink")<uint32>` Nature  (regMaps/p1) := uint32(claim_sources/p1/Nature_max  / nrHaPerCel);`
`      }`
`      `[`container`](/container "wikilink")` regionSets`
`      {`
`         `[`attribute`](/attribute "wikilink")<regMaps/p1>` Nature  (DomainGrid) := regMaps/p1Map;`
`         `[`attribute`](/attribute "wikilink")<regMaps/p1>` Living  (DomainGrid) := regMaps/p1Map;`
`         `[`attribute`](/attribute "wikilink")<regMaps/p2>` Working (DomainGrid) := regMaps/p2Map;`
`      }`
`      `[`unit`](/unit "wikilink")<uint16>` AtomicRegions := overlay(lu_type/PartioningName, DomainGrid, regionSets);`

`      `[`attribute`](/attribute "wikilink")<Bool>` InRegio (DomainGrid):`
`      [`
`       True, True, True, True, False, True,`
`       True, True, True, True, False, True,`
`       True, True, True, True, True,  True,`
`       True, True, True, True, True,  True,`
`       True, True, True, True, False, True,`
`       True, True, True, True, True,  True`
`      ];`
`      `[`attribute`](/attribute "wikilink")<Bool>` FreeLand (DomainGrid) := InRegio;`

`      `[`container`` ``Compacted`](/container "wikilink")
`      {`
`         `[`unit`](/unit "wikilink")<uint32>` ADomain := Subset(FreeLand = True), label = "allocation domain";`
` `
`         `[`attribute`](/attribute "wikilink")<ADomain>` BaseGrid (DomainGrid) := invert(ADomain/nr_OrgEntity);`
` `
`         `[`container`](/container "wikilink")` SuitabilityMaps`
`         {`
`            `[`attribute`](/attribute "wikilink")<EurM2>` Living  (ADomain) := source/Suitability/Living[ADomain/nr_orgEntity];`
`            `[`attribute`](/attribute "wikilink")<EurM2>` Working (ADomain) := source/Suitability/Working[ADomain/nr_orgEntity];`
`            `[`attribute`](/attribute "wikilink")<EurM2>` Nature  (ADomain) := source/Suitability/Nature[ADomain/nr_orgEntity];`
`         }`
`         `[`attribute`](/attribute "wikilink")<AtomicRegions>` AtomicRegionMap (ADomain) := AtomicRegions/UnionData[ADomain/nr_orgEntity];`
`      }`
`      `[`parameter`](/parameter "wikilink")<EurM2>` treshold := 0[EurM2];`
`      `[`container`` `](/container "wikilink")` FeasibleSolution;`
`  }`
`  `**[`container`](/container "wikilink")` ``allocate_discrete`` ``:=`` ``discrete_alloc(`**
`         `**`source/lu_type/name`**
`        `**`,source/Compacted/ADomain`**
`       `**`,source/Compacted/SuitabilityMaps`**
`        `**`,source/lu_type/partioning`**
`        `**`,source/lu_type/PartioningName`**
`        `**`,source/AtomicRegions`**
`        `**`,source/Compacted/AtomicRegionMap`**
`        `**`,source/claims_min`**
`        `**`,source/claims_max`**
`       `**`,source/treshold`**
`        `**`,source/FeasibleSolution`**
`     `**`)`**
`   {`
`      `[`attribute`](/attribute "wikilink")

alloc (DomainGrid) := landuse\[Source/Compacted/BaseGrid\];

`   }`
`}`

## result

The resulting data for this example:

|       |
|-------|
| alloc |
|       |
| 2     |
| 2     |
| 2     |
| 2     |
| 2     |

DomainGrid*, nr of rows = 6, nr of cols = 6*