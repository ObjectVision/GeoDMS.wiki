---
title: Allocation functions
permalink: /Allocation_functions/
---

*Allocation [functions](/Operators_and_functions "wikilink")
discrete_alloc*

## introduction

[Land Use Allocation](/Allocation "wikilink") is the process of the
assignment of land resources to various usage purposes. It is used to
find the allocation of [land use](/Land_Use "wikilink") to land units
that maximizes total suitability, given a set of claims, when endogenous
interactions are disregarded. The following two allocation processes are
dinstinguished:

1.  *continuous*: each unit of land is allocated to a percentage,
    indicating the expected value of each land use type for this land
    unit. The continuous allocation (aka probabilistic allocation) can
    be configured with the [loop](/loop "wikilink") operator, see for an
    example the Land Use Scanner Student Edition configuration.
2.  *discrete*: each unit of land is allocated to one out of a limited
    set of land use types. Use the discrete_alloc function, described in
    this page, for this allocation process.

## syntax

-   discrete_alloc(*TypeNames*, *LandUnitDomain*, *SuitabilityMaps*,
    *PartioningAttribute*, *PartioningName*, *AtomicRegions*,
    *AtomicRegionMap*, *MinClaims*, *MaxClaims*, *Threshold*,
    *FeasibleSolution*)

## definition

The discrete_alloc function is used to find the discrete allocation of
[land use](/Land_Use "wikilink") to land units that maximizes total
suitability under the constrains of minimum and maximum claims.

## arguments

The discrete_alloc function has 11 [arguments](/argument "wikilink"):

-   *[TypeNames](/TypeNames "wikilink")*: an
    [attribute](/attribute "wikilink") with the name of each land use
    type, [value type](/value_type "wikilink"): string;
-   *[LandUnitDomain](/LandUnitDomain "wikilink")*: the [domain
    unit](/domain_unit "wikilink") for which the allocation is
    calculated, [value type](/value_type "wikilink"): uint32;
-   *[SuitabilityMaps](/SuitabilityMaps "wikilink")*: a
    [container](/container "wikilink") with a suitability map for each
    land use type, [value type](/value_type "wikilink"): int32;
-   *[PartioningAttribute](/PartioningAttribute "wikilink")*: an
    [attribute](/attribute "wikilink") that maps each land use type to a
    [partitioning](/relation "wikilink") id (a set of
    [attributes](/attribute "wikilink") with uint8 [value
    type](/value_type "wikilink"));
-   *[PartioningName](/PartioningName "wikilink")*: an
    [attribute](/attribute "wikilink") that maps each
    [partitioning](/relation "wikilink") to a partitioning name such as
    "province" or "municipality", [value type](/value_type "wikilink"):
    string;
-   *[AtomicRegions](/AtomicRegions "wikilink")*: the [domain
    unit](/domain_unit "wikilink") defining the set of atomic regions,
    [value type](/value_type "wikilink"): uint16;
-   *[AtomicRegionMap](/AtomicRegionMap "wikilink")*: an
    [attribute](/attribute "wikilink") defining to which atomic region
    each land unit belongs, [value type](/value_type "wikilink"):
    uint16;
-   *[MinClaims](/MinClaims "wikilink")*: a
    [container](/container "wikilink") with for each land use type an
    [attribute](/attribute "wikilink") that defines for each region of
    the [partitioning](/relation "wikilink") that belongs to that land
    use type, the minimum number of land units that should be allocated
    to that land use type within the region, [value
    type](/value_type "wikilink"): uint32;
-   *[MaxClaims](/MaxClaims "wikilink")*: a
    [container](/container "wikilink") with for each land use type an
    [attribute](/attribute "wikilink") that defines for each region of
    the [partitioning](/relation "wikilink") that belongs to that land
    use type, the maximum number of land units that should be allocated
    to that land use type within the region, [value
    type](/value_type "wikilink"): uint32. Make sure that the total
    claims are larger or equal to the number of cells in the analysis;
-   [Threshold](/Threshold "wikilink"): a
    [parameter](/parameter "wikilink") defining the minimum suitability
    value that a land use type should have to get allocated, [value
    type](/value_type "wikilink") : int32;
-   *[FeasibleSolution](/FeasibleSolution "wikilink")*: arbitrary
    [container](/container "wikilink") for possible future use (empty
    container).

## results

The function results in the following set of subitems:

-   **landuse**: the attribute containing the allocated land use types
    for the land units. The [values unit](/values_unit "wikilink") of
    this [attribute](/attribute "wikilink") is set of land use types,
    the [domain unit](/domain_unit "wikilink") is the LandUnitDomain. If
    the LandUnitDomain is configured as subset of an original land use
    [grid](/grid "wikilink") domain, a [lookup](/lookup "wikilink")
    function can be used to relate the allocated results to the original
    land use grid (see the example).
-   **status**: a string [parameter](/parameter "wikilink") describing
    if the function resulted in an optimal solution or in not. In the
    latter case the reason why an optimal solution could not be reached
    is indicated.
-   **statusflag**: a boolean [parameter](/parameter "wikilink") with
    the value True if the function resulted in an optimal solution and
    False in all other cases.
-   **shadow_prices**: a [container](/container "wikilink") with
    [subitems](/subitem "wikilink") for each land use type. These
    [subitems](/subitem "wikilink") are
    [attributes](/attribute "wikilink") containing the shadow_prices for
    each land use type. The [value type](/value_type "wikilink") of
    these prices is int32. The [domain units](/domain_unit "wikilink")
    are the [domain units](/domain_unit "wikilink") of the claims for
    these land use types.
-   **total_allocated**: a [container](/container "wikilink") with
    [subitems](/subitem "wikilink") for each land use type. These
    [subitems](/subitem "wikilink") are
    [attributes](/attribute "wikilink") containing the number of
    allocated land units for each land use type. The [value
    type](/value_type "wikilink") of these numbers is uint32.The [domain
    units](/domain_unit "wikilink") are the [domain
    units](/domain_unit "wikilink") of the claims for these land use
    types.
-   **bid_price**: an [attribute](/attribute "wikilink") containing the
    resulting bid prices of the allocation process. The [values
    unit](/values_unit "wikilink") of this
    [attribute](/attribute "wikilink") is the same as the [values
    unit](/values_unit "wikilink") of the suitability maps, the [domain
    unit](/domain_unit "wikilink") is the LandUnitDomain.

## description

When applied iteratively and by incorporation of dynamic neighbourhood
enrichment, one can simulate land use change causeed by natural
processes.

When applied iteratively with a feedback from future (neigbourhood
dependend) yields on the current suitability, one can model a time
consistent market equilibrium.

More information on the discrete allocation function can alse be found
at our wiki.

## since version

5.15

## example

[`container`](/container "wikilink")` allocate_discrete := `
`   discrete_alloc(`
`       lu_type/name`
`      ,Compacted/ADomain`
`      ,Compacted/SuitabilityMaps`
`      ,lu_type/partioning`
`      ,lu_type/PartioningName`
`      ,AtomicRegions`
`      ,Compacted/AtomicRegionsMap`
`      ,claims_min`
`      ,claims_max`
`      ,threshold`
`      ,FeasibleSolution`
`   )`
` {`
`    `[`attribute`](/attribute "wikilink")<lu_type>` alloc (GridDomain) := `**`landuse`**`[Compacted/BaseGrid];`
` }`

## full script

-   [full discrete_alloc script](/full_discrete_alloc_script "wikilink")