---
title: Count
permalink: /Count/
---

*[Aggregation functions](/Aggregation_functions "wikilink") count*

## syntax

-   count(*a*)
-   count(*a*, *relation*)

## definition

-   count(*a*) results in an uint32 [parameter](/parameter "wikilink")
    with **the number of** non [null](/null "wikilink") values of
    [attribute](/attribute "wikilink") *a*.
-   count(*a*, *relation*) results in a an uint32
    [attribute](/attribute "wikilink") with **the number** of non
    [null](/null "wikilink") values of
    [attribute](/attribute "wikilink") *a*, grouped by
    *[relation](/relation "wikilink")*. The [domain
    unit](/domain_unit "wikilink") of the resulting
    [attribute](/attribute "wikilink") is the [values
    unit](/values_unit "wikilink") of the
    [relation](/relation "wikilink").

## applies to

-   [attribute](/attribute "wikilink") *a* with Numeric or Point [value
    type](/value_type "wikilink")
-   *[relation](/relation "wikilink")* with [value
    type](/value_type "wikilink") of the group CanBeDomainUnit

## conditions

The [domain](/domain_unit "wikilink") of
[arguments](/argument "wikilink") *a* and *relation* must match.

## since version

5.15

## example

[`parameter`](/parameter "wikilink")<uint32>` countNrInh                := `**`count`**`(City/NrInhabitants); result = 6`
[`attribute`](/attribute "wikilink")<uint32>` countNrInhRegion (Region) := `**`count`**`(City/NrInhabitants, City/Region_rel);`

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

|                      |
|----------------------|
| **countNrInhRegion** |
| **1**                |
| **2**                |
| **1**                |
| **1**                |
| **0**                |

*domain Region, nr of rows = 5*

## see also

-   [pcount](/pcount "wikilink")