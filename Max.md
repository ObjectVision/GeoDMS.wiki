---
title: Max
permalink: /Max/
---

*[Aggregation functions](/Aggregation_functions "wikilink") max(imum)*

## syntax

-   max(*a*)
-   max(*a*, *relation*)

## definition

-   max(*a*) results in a [parameter](/parameter "wikilink") with the
    **maximum** of the non [null](/null "wikilink") values of
    [attribute](/attribute "wikilink") *a*.
-   max(*a*, *relation*) results in an
    [attribute](/attribute "wikilink") with the **maximum** of the non
    [null](/null "wikilink") values of
    [attribute](/attribute "wikilink") *a*, grouped by
    *[relation](/relation "wikilink")*. The [domain
    unit](/domain_unit "wikilink") of the resulting
    [attribute](/attribute "wikilink") is the [values
    unit](/values_unit "wikilink") of the
    [relation](/relation "wikilink").

## description

The max function is not defined for boolean [data
items](/data_item "wikilink"), use the [all](/all "wikilink") function
instead.

If there are no values to be aggregated for a group, the resulting value
will be the minimum value for the [value type](/Value_Type "wikilink")
of [attribute](/attribute "wikilink") *a* (in the example: 0, the
minimum value for the value type: uint32) *.*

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
    [argument](/argument "wikilink") *a* and relation must match.

## since version

5.15

## example

[`parameter`](/parameter "wikilink")<uint32>` maxNrInh := `**`max`**`(City/NrInhabitants); result = 550`
[`parameter`](/parameter "wikilink")<uint32>` maxCity  := `**`max`**`(City/CityName)     ; result = ‘Utrecht’`
[`attribute`](/attribute "wikilink")<uint32>` maxNrInhRegion    (Region) := `**`max`**`(City/NrInhabitants, City/Region_rel);  `
[`attribute`](/attribute "wikilink")<uint32>` maxCityNameRegion (Region) := `**`max`**`(City/CityName, City/Region_rel);   `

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
| **maxNrInhRegion** | **maxCityNameRegion** |
| **550**            | **Amsterdam**         |
| **525**            | **Rotterdam**         |
| **300**            | **Utrecht**           |
| **200**            | **Eindhoven**         |
| **0**              |                       |

*domain Region, nr of rows = 5*

## see also

-   [min](/min "wikilink")
-   [max_index](/max_index "wikilink")