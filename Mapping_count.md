---
title: Mapping count
permalink: /Mapping_count/
---

*[Aggregation functions](/Aggregation_functions "wikilink")
mapping_count*

## syntax

-   mapping_count(*orgGridUnit*, *destGridUnit*, *[value
    type](/value_type "wikilink")*)

## definition

-   mapping_count(*orgGridUnit*, *destGridUnit*, *[value
    type](/value_type "wikilink")*) is defined as the **count of the
    number of cells** of the *orgGridUnit*
    [domain](/domain_unit "wikilink") in the *destGridUnit*
    [domain](/domain_unit "wikilink"), expressed in the *[value
    type](/value_type "wikilink")* [argument](/argument "wikilink").

## description

The mapping_count(*orgGridUnit*, *destGridUnit*, *uint32*) function is
synonym for
*[pcount](/pcount "wikilink")(mapping(*orgGridUnit*,*destGridUnit*))*.

Use the mapping_count function if the number of cells in the orgGridUnit
is very large (the mapping function would than also result in a large
[data item](/data_item "wikilink")).

The explicit configuration of the *[value type](/value_type "wikilink")*
[argument](/argument "wikilink") is also useful to limit the size of the
resulting [data item](/data_item "wikilink").

## applies to

[Domain units](/domain_unit "wikilink") *orgGridUnit* and *destGridUnit*
with a Point [value type](/value_type "wikilink") of the group
CanBeDomainUnit

## since version

7.160

## example

[`attribute`](/attribute "wikilink")<uint16>` countNr15Cells (GridDomain3000) := `**`mapping_count`**`(GridDomain15, GridDomain3000, uint16)`

|                |
|----------------|
| countNr15Cells |
| 40000          |
| 40000          |
| 40000          |
| 40000          |
| 40000          |
| 40000          |
| 40000          |
| 40000          |
| 40000          |

*domain GridDomain3000, nr of rows = 9*

## see also

-   [mapping](/mapping "wikilink")