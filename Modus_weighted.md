---
title: Modus weighted
permalink: /Modus_weighted/
---

*[Aggregation functions](/Aggregation_functions "wikilink")
modus_weighted*

## syntax

-   modus_weighted(*a*, *weight*)
-   modus_weighted(*a*, *weight*, *relation*)

## definition

-   modus_weighted(*a*, *weight*) results in the
    [parameter](/parameter "wikilink") with the **value of attribute *a*
    for the maximum sum** of the values of the *weight*
    [attribute](/attribute "wikilink").
-   modus_weighted(a, *weight*, *relation*) results in an
    [attribute](/attribute "wikilink") with the **values of attribute
    *a* for the maximum sum** of the values of the *weight*
    [attribute](/attribute "wikilink"), grouped by
    *[relation](/relation "wikilink")*. The [domain
    unit](/domain_unit "wikilink") of the resulting
    [attribute](/attribute "wikilink") is the [values
    unit](/values_unit "wikilink") of the
    [relation](/relation "wikilink").

## applies to

-   [attribute](/attribute "wikilink") *a* with uint2, uint4, uint8,
    uint16, uint32 or bool [value type](/value_type "wikilink")
-   [attribute](/attribute "wikilink") *weight* with Numeric [value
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
    [arguments](/argument "wikilink") *a*, *weight* and *relation* must
    match.

## since version

5.15

## example

[`parameter`](/parameter "wikilink")<uint32>` modus_wLifeStyleCode                := `**`modus_weighted`**`(City/LifeStyleCode, City/NrInhabitants); result = 0`
[`attribute`](/attribute "wikilink")<uint32>` modus_wLifeStyleCodeRegion (Region) :=`
`  "`**`modus_weighted`**`("`
`     "  City/LifeStyleCode"`
`     ", City/NrInhabitants`
`     ", City/Region_rel"`
`  ")";`

|                    |                    |                 |
|--------------------|--------------------|-----------------|
| City/LifeStyleCode | City/NrInhabitants | City/Region_rel |
| 2                  | 550                | 0               |
| 0                  | 525                | 1               |
| 1                  | 300                | 2               |
| 0                  | 500                | 1               |
| 1                  | 200                | 3               |
| 1                  | 175                | null            |
| null               | null               | 3               |

*domain City, nr of rows = 7*


|                          |
|--------------------------|
| **modus_wLifeStyleCode** |
| **2**                    |
| **0**                    |
| **1**                    |
| **1**                    |
| **null**                 |

*domain Region, nr of rows = 5*

## see also

-   [modus](/modus "wikilink")