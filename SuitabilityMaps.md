---
title: SuitabilityMaps
permalink: /SuitabilityMaps/
---

*[discrete_alloc function](/Allocation_functions "wikilink"), argument
3: SuitabilityMaps*

## definition

SuitabilityMaps is the third [argument](/argument "wikilink") of the
discrete_alloc function.

This [argument](/argument "wikilink") needs to refer to **a
[container](/container "wikilink") with as
[subitems](/subitem "wikilink") [attributes](/attribute "wikilink") for
each land use type**.

These [attributes](/attribute "wikilink") define the suitability for the
land use type for each land unit. It is advised to configure a monetary
[values unit](/values_unit "wikilink") (e.g. EuroPerHa) for these
[attributes](/attribute "wikilink").

The [domain unit](/domain_unit "wikilink") of these
[attributes](/attribute "wikilink") need to be the LandUnitDomain.

## applies

The [values unit](/values_unit "wikilink") of the each SuitabilityMap
with [value type](/value_type "wikilink"):int32

## conditions

The names of the SuitabilityMap [attributes](/attribute "wikilink") need
to match with the values of the TypeNames
[argument](/argument "wikilink").

## since version

5.15

## example

[`container`](/container "wikilink")` source`
`{`
`   `[`container`](/container "wikilink")` Suitability`
`   {`
`      `[`attribute`](/attribute "wikilink")<EurM2>` Living (GridDomain): `
`       [`
`        1 , 2,  5,  4,  3, 1,`
`        2,  5,  8,  9,  7, 3,`
`        4, 10, 12, 13, 12, 6,`
`        5, 11, 13, 14, 12, 6,`
`        4,  9,  9,  5,  3, 2,`
`        2,  2,  4,  3,  1, 1`
`       ];`
`       `[`attribute`](/attribute "wikilink")<EurM2>` Working (GridDomain):`
`       [`
`        1, 1, 2,  3,  4,  6,`
`        2, 3, 4,  6,  8,  9,`
`        2, 4, 9, 11, 12, 10,`
`        1, 3, 5,  9, 10,  6,`
`        2, 4, 5,  5,  3,  2,`
`        1, 1, 2,  1,  1,  1`
`       ];`
`       `[`attribute`](/attribute "wikilink")<EurM2>` Nature (GridDomain):`
`       [`
`        3, 3, 3, 2, 2, 2,`
`        3, 3, 2, 2, 2, 2,`
`        3, 2, 1, 1, 1, 1,`
`        3, 2, 1, 1 ,1, 2,`
`        3, 3, 2, 1, 2, 2,`
`        3, 3, 3, 3, 3, 3`
`       ];`
`    }`
`}`

[`container`](/container "wikilink")` Compacted`
`{`
`   `[`unit`](/unit "wikilink")<uint32>` ADomain := Subset(FreeLand = True), label = "allocation domain";`

`   `[`unit`](/unit "wikilink")<uint32>` SuitabilityMaps := Adomain`
`   {`
`      `[`attribute`](/attribute "wikilink")<EurM2>` Living  := Suitability/Living[ADomain/nr_orgEntity];`
`      `[`attribute`](/attribute "wikilink")<EurM2>` Working := Suitability/Working[ADomain/nr_orgEntity];`
`      `[`attribute`](/attribute "wikilink")<EurM2>` Nature  := Suitability/Nature[ADomain/nr_orgEntity];`
`    }`
`}`