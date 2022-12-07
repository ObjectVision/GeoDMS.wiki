---
title: Mean
permalink: /Mean/
---

*[Aggregation functions](/Aggregation_functions "wikilink") mean*

## syntax

-   mean(*a*)
-   mean(*a*, *relation*)

## definition

-   mean(*a*) results in a [parameter](/parameter "wikilink") with the
    **average** of the non [null](/null "wikilink") values of
    [attribute](/attribute "wikilink") *a*.
-   mean(*a*, relation) results in a an
    [attribute](/attribute "wikilink") with the **average** of the non
    [null](/null "wikilink") values of
    [attribute](/attribute "wikilink") *a*, grouped by
    *[relation](/relation "wikilink")*. The [domain
    unit](/domain_unit "wikilink") of the resulting
    [attribute](/attribute "wikilink") is the [values
    unit](/values_unit "wikilink") of the
    [relation](/relation "wikilink").

## applies to

-   [attribute](/attribute "wikilink") *a* with Numeric [value
    type](/value_type "wikilink")
-   *[relation](/relation "wikilink")* with [value
    type](/value_type "wikilink") of the group CanBeDomainUnit

## conditions

1.  The [values unit](/values_unit "wikilink") of the resulting [data
    item](/data_item "wikilink") should match with regard to [value
    type](/value_type "wikilink") and [metric](/metric "wikilink") with
    the [values unit](/values_unit "wikilink") of
    [attribute](/attribute "wikilink") *a*.
2.  The [domain](/domain_unit "wikilink") of
    [argument](/argument "wikilink") *a* and *relation* must match.

## since version

5.15

## example

[`parameter`](/parameter "wikilink")<uint32>` meanNrInh                := `**`mean`**`(City/NrInhabitants); result = 375`
[`attribute`](/attribute "wikilink")<uint32>` meanNrInhRegion (Region) := `**`mean`**`(City/NrInhabitants, City/Region_rel);`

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

*domain City, nr of rows = 7

*

|                     |
|---------------------|
| **meanNrInhRegion** |
| **550**             |
| **512.5**           |
| **300**             |
| **200**             |
| **null**            |

*domain Region, nr of rows = 5*