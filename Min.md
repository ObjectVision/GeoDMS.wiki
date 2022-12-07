---
title: Min
permalink: /Min/
---

*[Aggregation functions](/Aggregation_functions "wikilink") min(imum)*

## syntax

-   min(*a*)
-   min(*a*, *relation*)

## definition

-   min(*a*) results in a [parameter](/parameter "wikilink") with the
    **minimum** of the non [null](/null "wikilink") values of
    [attribute](/attribute "wikilink") *a*.
-   min(*a*, *relation*) results in an
    [attribute](/attribute "wikilink") with the **minimum** of the non
    [null](/null "wikilink") values of
    [attribute](/attribute "wikilink") *a*, grouped by
    *[relation](/relation "wikilink")*. The [domain
    unit](/domain_unit "wikilink") of the resulting
    [attribute](/attribute "wikilink") is the [values
    unit](/values_unit "wikilink") of the
    [relation](/relation "wikilink").

## description

The min function is not defined for boolean [data
items](/data_item "wikilink"), use the [any](/any "wikilink") function
instead.

If there are no values to be aggregated for a group, the resulting value
will be the maximum value for the [value type](/Value_Type "wikilink")
of [attribute](/attribute "wikilink") *a* (in the example: 4294967294,
the maximum value for the value type: uint32) *.*

## applies to

-   [attribute](/attribute "wikilink") *a* with Numeric, Point or string
    [value type](/value_type "wikilink")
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

[`parameter`](/parameter "wikilink")<uint32>` minNrInh := `**`min`**`(City/NrInhabitants); result = 175`
[`parameter`](/parameter "wikilink")<string>` minCity  := `**`min`**`(City/CityName);      result = ‘Amsterdam’`

[`attribute`](/attribute "wikilink")<uint32>` minNrInhRegion    (Region) := `**`min`**`(City/NrInhabitants, City/Region_rel);  `
[`attribute`](/attribute "wikilink")<string>` minCityNameRegion (Region) := `**`min`**`(City/CityName, City/Region_rel); `

|                    |               |                 |
|--------------------|---------------|-----------------|
| City/NrInhabitants | City/CityName | City/Region_rel |
| 550                | Amsterdam     | 0               |
| 525                | Rotterdam     | 1               |
| 300                | Utrecht       | 2               |
| 500                | DenHaag       | 1               |
| 200                | Eindhoven     | 3               |
| 175                | Haarlem       | null            |
| null               | null          | 3               |

*domain City, nr of rows = 7*

|                    |                       |
|--------------------|-----------------------|
| **minNrInhRegion** | **minCityNameRegion** |
| **550**            | **Amsterdam**         |
| **500**            | **DenHaag**           |
| **300**            | **Utrecht**           |
| **200**            | **Eindhoven**         |
| **4294967294**     | **ÿÿÿÿ**              |

*domain Region, nr of rows = 5*
*1) ÿÿÿÿ represents the max value for strings*

## see also

-   [max](/max "wikilink")
-   [min_index](/min_index "wikilink")