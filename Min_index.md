---
title: Min index
permalink: /Min_index/
---

*[Aggregation functions](/Aggregation_functions "wikilink") min_index*

## syntax

-   min_index(*a*)
-   min_index(*a*, *relation*)

## definition

-   min_index(*a*) results in a [parameter](/parameter "wikilink") with
    the [index number](/index_numbers "wikilink") of the **minimum**
    value of the non [null](/null "wikilink") values of
    [attribute](/attribute "wikilink") *a*.
-   min_index(*a*, *relation*) results in an
    [attribute](/attribute "wikilink") with the [index
    numbers](/index_numbers "wikilink") of the **minimum** values of the
    non [null](/null "wikilink") values of
    [attribute](/attribute "wikilink") *a*, grouped by
    *[relation](/relation "wikilink")*. The [domain
    unit](/domain_unit "wikilink") of the resulting
    [attribute](/attribute "wikilink") is the [values
    unit](/values_unit "wikilink") of the
    [relation](/relation "wikilink").attribute\]\].

## description

The min_index function is not defined for string [data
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

[`parameter`](/parameter "wikilink")<City>` min_index_NrInh                := `**`min_index`**`(City/NrInhabitants); result = 5`
[`attribute`](/attribute "wikilink")<City>` min_index_NrInhRegion (Region) := `**`min_index`**`(City/NrInhabitants, City/Region_rel);`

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
| **min_index_NrInhRegion** |
| **0**                     |
| **3**                     |
| **2**                     |
| **4**                     |
| **null**                  |

*domain Region, nr of rows = 5*

## see also

-   [max_index](/max_index "wikilink")
-   [min](/min "wikilink")