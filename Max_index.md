---
title: Max index
permalink: /Max_index/
---

*[Aggregation functions](/Aggregation_functions "wikilink") max_index*

## syntax

-   max_index(*a*)
-   max_index(*a*, *relation*)

## definition

-   max_index(*a*) results in a [parameter](/parameter "wikilink") with
    the [index number](/index_numbers "wikilink") of the **maximum**
    value of the non [null](/null "wikilink") values of
    [attribute](/attribute "wikilink") *a*.
-   max_index(*a*, *relation*) results in an
    [attribute](/attribute "wikilink") with the [index
    numbers](/index_numbers "wikilink") of the **maximum** values of the
    non [null](/null "wikilink") values of
    [attribute](/attribute "wikilink") *a*, grouped by
    *[relation](/relation "wikilink")*. The [domain
    unit](/domain_unit "wikilink") of the resulting
    [attribute](/attribute "wikilink") is the [values
    unit](/values_unit "wikilink") of the
    [relation](/relation "wikilink").

## description

The max_index function is not defined for string [data
items](/data_item "wikilink").

## applies to

-   [attribute](/attribute "wikilink") *a* with Numeric, Point or
    boolean [value type](/value_type "wikilink").
-   *[relation](/relation "wikilink")* with [value
    type](/value_type "wikilink") of the group CanBeDomainUnit

## conditions

The [values unit](/values_unit "wikilink") of the resulting [data
item](/data_item "wikilink") should be the [domain
unit](/domain_unit "wikilink") of [argument](/argument "wikilink") *a*.

## since version

7.184

## example

[`parameter`](/parameter "wikilink")<City>` max_index_NrInh                := `**`max_index`**`(City/NrInhabitants); result = 0`
[`attribute`](/attribute "wikilink")<City>` max_index_NrInhRegion (Region) := `**`max_index`**`(City/NrInhabitants, City/Region_rel);`

|                    |                 |
|--------------------|-----------------|
| City/NrInhabitants | City/Region_rel |
| 550                | 0               |
| 525                | 1               |
| 300                | 2               |
| 500                | 1               |
| 200                | 3               |
| 175                | null            |
| null               | 3               |

*domain City, nr of rows = 7*

|                           |
|---------------------------|
| **max_index_NrInhRegion** |
| **0**                     |
| **1**                     |
| **2**                     |
| **4**                     |
| **null**                  |

*domain Region, nr of rows = 5*

## see also

-   [min_index](/min_index "wikilink")
-   [max](/max "wikilink")