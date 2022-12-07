---
title: LandUnitDomain
permalink: /LandUnitDomain/
---

*[discrete_alloc function](/Allocation_functions "wikilink"), argument
2: LandUnitDomain*

## definition

*LandUnitDomain* is the second [argument](/argument "wikilink") of the
discrete_alloc function.

*LandUnitDomain* is the [domain unit](/domain_unit "wikilink") of the
set of land units to be allocated, usually a [grid](/grid "wikilink")
domain.

## description

The LandUnitDomain is often configured as a subset of a land use map
grid domain (see the example).

The selection criteria specifies if a land unit will be allocated (free
land cells) or not as it is e.g. not located in the study area or
exogeneous land use like water.

If the number of free land cells is substantial less than the number of
cells of the original land use [grid](/grid "wikilink") domain, it is
advised to configure the LandUnitDomain as a subset. This increases the
performance of the discrete_alloc function.

## applies to

-   [unit](/unit "wikilink") LandUnitDomain with [value
    type](/value_type "wikilink") group: CanBeDomainUnit

## conditions

The LandUnitDomain needs to match with the resulting
[attribute](/attribute "wikilink") of the discrete_alloc function called
landuse.

All SuitabilityMaps need to have the LandUnitDomain as [domain
unit](/domain_unit "wikilink").

The AtomicRegionMap need to have the LandUnitDomain as [domain
unit](/domain_unit "wikilink").

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<boolean>` FreeLand (GridDomain) := InRegio;`
[`unit`](/unit "wikilink")<uint32>`       ADomain               := Subset(FreeLand), label = "allocation domain";`