---
title: Variance
permalink: /Variance/
---

*[Aggregation functions](/Aggregation_functions "wikilink") variance*

## syntax

-   var(*a*)
-   var(*a*, *relation*)

## definition

-   var(*a*) results in a [parameter](/parameter "wikilink") with the
    **variance** of the non null values of
    [attribute](/attribute "wikilink") *a*.
-   var(*a*, *relation*) results in an
    [attribute](/attribute "wikilink") with the **variance** of the non
    [null](/null "wikilink") values of
    [attribute](/attribute "wikilink") a, grouped by
    *[relation](/relation "wikilink")*. The [domain
    unit](/domain_unit "wikilink") of the resulting
    [attribute](/attribute "wikilink") is the [values
    unit](/values_unit "wikilink") of the
    [relation](/relation "wikilink").

## description

The variance is calculated as the square of the sum of the differences
of each value and the mean value of the distribution. This square is
divided by the number of values (n).

This way of calculating the variance is different from e.g. the ms Excel
VAR function, which divides the sum of the differences by n-1.

## applies to

-   [attribute](/attribute "wikilink") *a* with Numeric [value
    type](/value_type "wikilink")
-   *[relation](/relation "wikilink")* with [value
    type](/value_type "wikilink") of the group CanBeDomainUnit

## conditions

1.  The [value type](/value_type "wikilink") of
    [argument](/argument "wikilink") a and the resulting [data
    item](/data_item "wikilink") must match.
2.  The domain of arguments a and relation must match.

## since version

5.15

## example

[`parameter`](/parameter "wikilink")<float32>` varNrInh                := `**`var`**`(float32(City/NrInhabitants)); result = 24166.67`
[`attribute`](/attribute "wikilink")<float32>` varNrInhRegion (Region) := `**`var`**`(float32(City/NrInhabitants), City/Region_rel);`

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
| **varNrInhRegion** |
| **0**              |
| **156.25**         |
| **0**              |
| **0**              |
| **null**           |

*domain Region, nr of rows = 5*

## see also

[Standard deviance(sd)](/Standard_deviance(sd) "wikilink")