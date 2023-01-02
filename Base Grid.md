---
title: Base Grid
permalink: /Base_Grid/
---

A [grid](/Grid "wikilink") defines a two-dimensional structure in which
each cell has a value. But for some
[functions](/Operators_and_functions "wikilink") many cells might be
irrelevant. Think for example of a [land use
allocation](/Allocation "wikilink") function that does not allocate sea
cells.

If the number of irrelevant cells is substantial, it is more efficient
to apply [functions](/Operators_and_functions "wikilink") on a
[subset](/subset "wikilink") of the [grid](/Grid "wikilink") cells. This
[subset](/subset "wikilink") only contains the cells that are relevant.
A Base Grid attribute is configured as the
[relation](/relation "wikilink") for the grid domain unit towards the
one-dimensional subset domain (usually a uint32 [domain
unit](/domain_unit "wikilink")). This basegrid is used to convert the
results at the subset domain back to the original grid domain. This is
necessary for the visualisation in a Map View.

## *example*

[`attribute`](/attribute "wikilink")<bool>` IsAllocatable (GridDomain) := LandUseType == luEndogenous`

[`unit`](/unit "wikilink")<uint32>` FreeLandCells := Subset(IsAllocatable)`
`{`
`   `[`attribute`](/attribute "wikilink")<FreeLandCells>` permutation                   := rnd_permutation(0, rnd_FreeLandCells);`
`   `[`attribute`](/attribute "wikilink")<GridDomain>`    nr_OrgEntity2 (FreeLandCells) := nr_OrgEntity[permutation];`
`   `[`attribute`](/attribute "wikilink")<FreeLandCells>` BaseGrid      (GridDomain)    := invert(nr_OrgEntity2);`
`}`

[`attribute`](/attribute "wikilink")<dollar_ha>`                     Residential  (FreeLandCells) := SuitabilityMap/Residential[FreeLandCells/nr_OrgEntity2];`
[`attribute`](/attribute "wikilink")<Classifications/LU/Endogenous>` landuse_grid (GridDomain)    := landuse[Compact/FreeLandCells/BaseGrid];`

-   The **IsAllocatable** [attribute](/attribute "wikilink") is a
    boolean [attribute](/attribute "wikilink") defining the condition
    for the selection of allocatable cells.
-   The **FreeLandCells** [unit](/unit "wikilink") is the [domain
    unit](/domain_unit "wikilink") of the allocatable cells. A random
    permutation is used in this domain to process all grid cells in a
    random order. This is usefull if the suitability maps are not
    distinctive enough, resulting in multiple cells with the same
    suitability. The random order prevents in this situation an
    allocation mainly derived from the grid cell coordinate.
-   The **BaseGrid** [attribute](/attribute "wikilink") defines the
    [relation](/relation "wikilink") from the GridDomain domain unit
    towards the FreeLandCells domain.
-   The **Residential** [attribute](/attribute "wikilink") presents an
    example of how to relate an [attribute](/attribute "wikilink") (in
    this case the suitability map for Residential) from the GridDomain
    towards the FreeLandCells [domain](/domain_unit "wikilink").
-   The **landuse_grid** [attribute](/attribute "wikilink") presents an
    example of how to to relate the results of the allocation at the
    FreeLandCells domain backwards to the GridDomain.