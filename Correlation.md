---
title: Correlation
permalink: /Correlation/
---

*[Aggregation functions](/Aggregation_functions "wikilink") correlation*

## syntax

-   corr(*a*, *b*)
-   corr(*a*, *b*, *relation*)

## definition

-   corr(*a*, *b*) results in the **correlation** coefficient of
    [attributes](/attribute "wikilink") *a* and *b*.
-   corr(*a*,*b*, *relation*) results in the **correlation** coefficient
    of [attributes](/attribute "wikilink") *a* and *b*, grouped by
    *[relation](/relation "wikilink")*. The [domain
    unit](/domain_unit "wikilink") of the resulting
    [attribute](/attribute "wikilink") is the [values
    unit](/values_unit "wikilink") of the
    [relation](/relation "wikilink").

The [value type](/value_type "wikilink") of the resulting [data
item](/data_item "wikilink") is float32 or float64.

## applies to

-   [attribute](/attribute "wikilink") *a* and *b* with Numeric [value
    type](/value_type "wikilink")
-   *[relation](/relation "wikilink")* with [value
    type](/value_type "wikilink") of the group CanBeDomainUnit

## conditions

1.  The [value type](/value_type "wikilink") of the
    [arguments](/argument "wikilink") *a* and *b* must match.
2.  The [domain](/domain_unit "wikilink") of
    [arguments](/argument "wikilink") *a*, *b* and *relation* must
    match.

## since version

5.15

## example

[`parameter`](/parameter "wikilink")<float32>` corrNrInhabitantsTemp                := `**`corr`**`(float32(City/NrInhabitants), City/avgDailyTemperature); result = -0.89948`
[`attribute`](/attribute "wikilink")<float32>` corrNrInhabitantsTempRegion (Region) :=`
`    `**`corr`**`(`
`       float32(City/NrInhabitants)`
`      ,City/avgDailyTemperature`
`      ,City/RegionNr`
`   );`

|                    |                          |                 |
|--------------------|--------------------------|-----------------|
| City/NrInhabitants | City/avgDailyTemperature | City/Region_rel |
| 550                | 12                       | 0               |
| 525                | 11                       | 1               |
| 300                | null                     | 2               |
| 500                | 11                       | 1               |
| 200                | 14                       | 3               |
| 175                | null                     | null            |
| null               | 14                       | 3               |

*domain City, nr of rows = 7*

|                                 |
|---------------------------------|
| **corrNrInhabitantsTempRegion** |
| **null**                        |
| **null**                        |
| **null**                        |
| **null**                        |
| **null**                        |

*domain Region, nr of rows = 5*