---
title: AtomicRegionMap
permalink: /AtomicRegionMap/
---

*[discrete_alloc function](/Allocation_functions "wikilink"), argument
7: AtomicRegionMap*

## definition

*AtomicRegionMap* is the seventh argument of the discrete_alloc
function.

*AtomicRegionMap* is an [attribute](/attribute "wikilink") that defines
**to which atomic region each land unit** belongs.

The [values unit](/values_unit "wikilink") of this
[attribute](/attribute "wikilink") must be the AtomicRegions
[unit](/unit "wikilink"), the [domain unit](/domain_unit "wikilink") the
LandUnitDomain [unit](/unit "wikilink").

## description

If the [overlay](/overlay "wikilink") function is used to derive a
AtomicRegions [unit](/unit "wikilink"), the resulting UnionData
[subitem](/subitem "wikilink") of this function can be used as a base
for an AtomicRegionMap, see the example.

The [lookup](/lookup "wikilink") operator is needed to relate the
UnionData subitem to the LandUnitDomain for which the actual allocation
is performed.

## applies to

[attribute](/attribute "wikilink") AtomicRegionMap with [value
types](/value_type "wikilink"):

-   uint8 or
-   uint16

## since version

5.15

## example

[`unit`](/unit "wikilink")<uint8>` lu_type: nrofrows = 3`
`{ `
`   `[`attribute`](/attribute "wikilink")<string>` PartioningName: ['Living','Working','Nature'];`
`}`
[`container`](/container "wikilink")` regionSets`
`{`
`   `[`attribute`](/attribute "wikilink")<regMaps/p1>` Nature  (DomainGrid) := regMaps/p1Map;`
`   `[`attribute`](/attribute "wikilink")<regMaps/p1>` Living  (DomainGrid) := regMaps/p1Map;`
`   `[`attribute`](/attribute "wikilink")<regMaps/p2>` Working (DomainGrid) := regMaps/p2Map;`
`} `

[`unit`](/unit "wikilink")<uint16>`             AtomicRegions             := overlay(lu_type/PartioningName, DomainGrid, regionSets);`
[`attribute`](/attribute "wikilink")<AtomicRegions>` AtomicRegionMap (ADomain) := AtomicRegions/UnionData[ADomain/nr_orgEntity];`