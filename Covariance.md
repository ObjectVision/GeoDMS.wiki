---
title: Covariance
permalink: /Covariance/
---

*[Aggregation functions](/Aggregation_functions "wikilink") co-variance*

## syntax

-   cov(*a*, *b*)
-   cov(*a*, *b*, *relation*)

## definition

-   cov(*a*, *b*) results in a [parameter](/parameter "wikilink") with
    the **co-variance** of [attributes](/attribute "wikilink") *a* and
    *b*.
-   cov(*a*, *b*, *relation*) results in an
    [attribute](/attribute "wikilink") with the **co-variance** of
    [attribute](/attribute "wikilink")*s* a and *b*, grouped by
    *[relation](/relation "wikilink")*. The [domain
    unit](/domain_unit "wikilink") of the resulting
    [attribute](/attribute "wikilink") is the [values
    unit](/values_unit "wikilink") of the
    [relation](/relation "wikilink").

The [value type](/value_type "wikilink") of the resulting [data
item](/data_item "wikilink") is float32 or float64.

## applies to

-   [attribute](/attribute "wikilink") a and b with Numeric [value
    type](/value_type "wikilink")
-   [relation](/relation "wikilink") with [value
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

[`parameter`](/parameter "wikilink")<float32>` covNrInhabitantsTemp                := `**`cov`**`(float32(City/NrInhabitants), City/avgDailyTemperature); result = -156.25`
[`attribute`](/attribute "wikilink")<float32>` covNrInhabitantsTempRegion (Region) :=`
`  `**`cov`**`(`
`       float32(City/NrInhabitants)`
`     , City/avgDailyTemperature`
`     , City/RegionNr`
`  );`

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

|                                |
|--------------------------------|
| **covNrInhabitantsTempRegion** |
| **0**                          |
| **0**                          |
| **null**                       |
| **0**                          |
| **null**                       |

*domain Region, nr of rows = 5*