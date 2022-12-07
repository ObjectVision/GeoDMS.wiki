---
title: Standard deviance(sd)
permalink: /Standard_deviance(sd)/
---

*[Aggregation functions](/Aggregation_functions "wikilink") standard
deviance*

## syntax

-   sd(*a*)
-   sd(*a*, *relation*)

## definition

-   sd(*a*) results in a [parameter](/parameter "wikilink") with the
    **standard deviance** of the non [null](/null "wikilink") values of
    [attribute](/attribute "wikilink") *a*.
-   sd(*a*, *relation*) results in an [attribute](/attribute "wikilink")
    with the **standard deviance** of the non [null](/null "wikilink")
    values of [attribute](/attribute "wikilink") *a*, grouped by
    *[relation](/relation "wikilink")*. The [domain
    unit](/domain_unit "wikilink") of the resulting
    [attribute](/attribute "wikilink") is the [values
    unit](/values_unit "wikilink") of the
    [relation](/relation "wikilink").

## description

The standard deviation is calculated as the square of the sum of the
differences of each value related to the mean value. This square is
divided by the number of values (n) and from this division the square
root is taken.

This way of calculating the standard deviation is different from e.g.
the ms Excel STDEV function, which divides the sum of the differences by
n -1.

## applies to

-   [attribute](/attribute "wikilink") *a* with Numeric [value
    type](/value_type "wikilink")
-   *[relation](/relation "wikilink")* with [value
    type](/value_type "wikilink") of the group CanBeDomainUnit

## conditions

1.  The [value type](/value_type "wikilink") of
    [argument](/argument "wikilink") *a* and the resulting [data
    item](/data_item "wikilink") must match.
2.  The [domain](/domain_unit "wikilink") of
    [arguments](/argument "wikilink") *a* and *relation* must match.

## since version

5.15

## example

[`parameter`](/parameter "wikilink")<float32>` sdNrInh                := `**`sd`**`(float32(City/NrInhabitants));result = 155.46`
[`attribute`](/attribute "wikilink")<float32>` sdNrInhRegion (Region) := `**`sd`**`(float32(City/NrInhabitants), City/Region_rel);`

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

|                   |
|-------------------|
| **sdNrInhRegion** |
| **0**             |
| **12.5**          |
| **0**             |
| **0**             |
| **null**          |

*domain Region, nr of rows = 5*

## **see also**

-   [(var)iance](/variance "wikilink")