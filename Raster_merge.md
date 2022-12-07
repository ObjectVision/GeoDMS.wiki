---
title: Raster merge
permalink: /Raster_merge/
---

*[Grid functions](/Grid_functions "wikilink") raster_merge*

## syntax

-   raster_merge(*target_grid_domain*, *valuesunit*,
    *sub_grid_data_item_1*, ..., *sub_grid_data_item_n*)
-   raster_merge(*indexmap*, *valuesunit*, *valuesunit*,
    *sub_grid_data_item_1*, ..., *sub_grid_data_item_n*)

## definition

raster_merge(*target_grid_domain*, *valuesunit*, *sub_grid_data_item_1*,
..., *sub_grid_data_item_n*) results in raster-data merged from the
given sub_grid_data_items.

-   The [domain unit](/domain_unit "wikilink") of the resulting [data
    item](/data_item "wikilink") is configured as first
    [argument](/argument "wikilink").
-   The [values unit](/values_unit "wikilink") of the resulting [data
    item](/data_item "wikilink") is configured as second
    [argument](/argument "wikilink").

This variant can be used if the projection information can be derived
from the [domain units](/domain_unit "wikilink") of the sub_grid domains
and the cell size of the *target_grid_domain* equals the cell size of
the sub_grid domains. This raster_merge variant can be used both to
merge data from smaller sub_grid domains to a larger target grid domains
or vice versa.

raster_merge(*indexmap*, *valuesunit*, *valuesunit*,
*sub_grid_data_item_1*, ..., *sub_grid_data_item_n*) results in
raster-data merged from the given sub_grid_data_items.

-   The [domain unit](/domain_unit "wikilink") of the resulting item is
    equal to the domain unit of the first
    [argument](/argument "wikilink") *indexmap*. This *indexmap*
    [argument](/argument "wikilink") contains sequence numbers of the
    configured sub_grid_data_items, 0 refers to *sub_grid_data_item_1*,
    1 to *sub_grid_data_item_1*, ..., n-1 to*sub_grid_data_item_n*..
-   The [values unit](/values_unit "wikilink") of the resulting [data
    item](/data_item "wikilink") is configured as second
    [argument](/argument "wikilink").

At locations with *indexmap* values \>= n or outside the
[domain](/domain_unit "wikilink") of the indicated sub_grid, the result
will be [null](/null "wikilink").

## applies to

-   [attribute](/attribute "wikilink") *indexmap* with uint16 [value
    type](/value_type "wikilink")
-   *valuesunit* must have a numeric [value
    type](/value_type "wikilink")
-   *sub_grid_data_item_1*, ..., *sub_grid_data_item_n* must have the
    same [values unit](/values_unit "wikilink")
-   The [value type](/value_type "wikilink") of the *target_grid_domain*
    and the sub_grids must match.

## conditions

1.  The *indexmap* [argument](/argument "wikilink") must have a [domain
    unit](/domain_unit "wikilink") with a Point [value
    type](/value_type "wikilink") of the group CanBeDomainUnit.
2.  all sub_grid_data_items must have a [domain
    unit](/domain_unit "wikilink") with a Point [value
    type](/value_type "wikilink") of the group CanBeDomainUnit.
3.  all sub_grids must have a compatible projections as the
    *target_grid_domain* and the [domain unit](/domain_unit "wikilink")
    of the *indexmap* [argument](/argument "wikilink")

## See also

[Merge](/Merge "wikilink")

## since

-   raster_merge(target_domain, valuesunit, subgrid_1, ..., subgrid_n):
    7.101
-   raster_merge(indexmap, valuesunit, subgrid_1, ..., subgrid_n): 7.013

## example

[`attribute`](/attribute "wikilink")<uint16>` indexmap (DomainM):=`
`  switch(`
`     case(pointRow(id(DomainM)) <  2s && pointCol(id(DomainM)) <  2s, 0)`
`    ,case(pointRow(id(DomainM)) >= 2s && pointCol(id(DomainM)) <  2s, 1)`
`    ,case(pointRow(id(DomainM)) >= 2s && pointCol(id(DomainM)) >= 2s, 2)`
`    ,3`
`  );`
`    `
[`container`](/container "wikilink")` SubGrids`
`{`
`   `[`unit`](/unit "wikilink")<spoint>` DomainA := range(DomainM, point(0s,0s), point(2s,2s));`
`   `[`unit`](/unit "wikilink")<spoint>` DomainB := range(DomainM, point(2s,0s), point(5s,2s));`
`   `[`unit`](/unit "wikilink")<spoint>` DomainC := range(DomainM, point(3s,2s), point(5s,5s));`
`   `[`unit`](/unit "wikilink")<spoint>` DomainD := range(DomainM, point(0s,2s), point(3s,5s));`
`}`

`unit`<uint8>` codes;`

[`attribute`](/attribute "wikilink")<codes>` ToBeMergedI   (SubGrids/DomainA) := const(10, SubGrids/DomainA, codes);`
[`attribute`](/attribute "wikilink")<codes>` ToBeMergedII  (SubGrids/DomainB) := const(20, SubGrids/DomainB, codes); `
[`attribute`](/attribute "wikilink")<codes>` ToBeMergedIII (SubGrids/DomainC) := const(30, SubGrids/DomainC, codes);`
[`attribute`](/attribute "wikilink")<codes>` ToBeMergedIV  (SubGrids/DomainD) := const(40, SubGrids/DomainD, codes);`

`Example I: `
[`attribute`](/attribute "wikilink")<codes>` raster_merged (DomainM) := `**`raster_merge`**`(DomainM, codes, ToBeMergedI, ToBeMergedII, ToBeMergedIII, ToBeMergedIV);`

`Example II: `
[`attribute`](/attribute "wikilink")<codes>` raster_merged (DomainM) := `**`raster_merge`**`(indexmap,codes, ToBeMergedI, ToBeMergedII, ToBeMergedIII, ToBeMergedIV);`

|          |
|----------|
| indexmap |
| 0        |
| 0        |
| 1        |
| 1        |
| 1        |

*DomainM, nr of rows = 5, nr of cols = 5*

|             |
|-------------|
| ToBeMergedI |
| 10          |
| 10          |

*DomainA, nr of rows = 2, nr of cols = 2*

|              |
|--------------|
| ToBeMergedII |
| 20           |
| 20           |
| 20           |

*DomainB, nr of rows = 3, nr of cols = 2*

|               |
|---------------|
| ToBeMergedIII |
| 30            |
| 30            |

*DomainC, nr of rows = 2, nr of cols = 3*

|              |
|--------------|
| ToBeMergedIV |
| 40           |
| 40           |
| 40           |

*DomainD, nr of rows = 3, nr of cols = 3*

|                   |
|-------------------|
| **raster_merged** |
| **10**            |
| **10**            |
| **20**            |
| **20**            |
| **20**            |

*DomainM, nr of rows = 5, nr of cols = 5*