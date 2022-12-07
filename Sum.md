---
title: Sum
permalink: /Sum/
---

*[Aggregation functions](/Aggregation_functions "wikilink") sum*

## syntax

-   sum(*a*)
-   sum(*a*, *relation*)
-   sum_x(a) or sum_x(a, relation) where x in {(\|u)int(8\|16\|32\|64),
    float64, (i\|u\|d)point }

## definition

-   sum(*a*) results in a [parameter](/parameter "wikilink") with the
    **sum** of the non null values of [attribute](/attribute "wikilink")
    *a*.
-   sum(*a*, *relation*) results in an attribute with the **sum** of the
    non null values of [attribute](/attribute "wikilink") *a*, grouped
    by *[relation](/relation "wikilink")*. The [domain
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
    [argument](/argument "wikilink") *a* and
    *[relation](/relation "wikilink")* must match.

## since version

5.15

## example

[`parameter`](/parameter "wikilink")<uint32>` sumNrInh                := `**`sum`**`(City/NrInhabitants); result = 2250`
[`attribute`](/attribute "wikilink")<uint32>` sumNrInhRegion (Region)):= `**`sum`**`(City/NrInhabitants, City/Region_rel);`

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


|                    |
|--------------------|
| **sumNrInhRegion** |
| **550**            |
| **1025**           |
| **300**            |
| **200**            |
| **0**              |

*domain Region, nr of rows = 5*