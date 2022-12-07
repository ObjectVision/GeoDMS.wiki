---
title: Modus
permalink: /Modus/
---

*[Aggregation functions](/Aggregation_functions "wikilink") modus*

## syntax

-   modus(*a*)
-   modus(*a*, *relation*)

## definition

-   modus(*a*) results in a [parameter](/parameter "wikilink") with the
    **most occurring** non [null](/null "wikilink") value of
    [attribute](/attribute "wikilink") *a*.
-   modus(*a*, *relation*) results in an
    [attribute](/attribute "wikilink") with the **most occurring** non
    null value of [attribute](/attribute "wikilink") *a*, grouped by
    *[relation](/relation "wikilink")*. The [domain
    unit](/domain_unit "wikilink") of the resulting
    [attribute](/attribute "wikilink") is the [values
    unit](/values_unit "wikilink") of the
    [relation](/relation "wikilink").

## description

An [attribute](/attribute "wikilink") might contain multiple most
occurring non null values. In these cases, the modus function results in
the lowest most occurring non null value, independent from the sequence
of the values in the attribute, see also example 2.

## applies to

-   [attribute](/attribute "wikilink") *a* with uint2, uint4, uint8,
    uint16, uint32 or bool [value type](/value_type "wikilink")
-   *[relation](/relation "wikilink")* with [value
    type](/value_type "wikilink") of the goup CanBeDomainUnit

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

## example 1

[`parameter`](/parameter "wikilink")<uint32>` modusLifeStyleCode                      := `**`modus`**`(City/LifeStyleCode); result = 1`
[`attribute`](/attribute "wikilink")<uint32>` modusLifeStyleCodeRegion (RegionDomain) := `**`modus`**`(City/LifeStyleCode, City/Region_rel);`

|                    |                 |
|--------------------|-----------------|
| City/LifeStyleCode | City/Region_rel |
| 2                  | 0               |
| 0                  | 1               |
| 1                  | 2               |
| 0                  | 1               |
| 1                  | 3               |
| 1                  | null            |
| null               | 3               |

*domain City, nr of rows = 7*

|                        |
|------------------------|
| **modusLifeStyleCode** |
| **2**                  |
| **0**                  |
| **1**                  |
| **1**                  |
| **null**               |

*domain Region, nr of rows = 5*

## example 2

[`parameter`](/parameter "wikilink")<uint32>` modusSeqA := `**`modus`**`(City/SeqA); result = 1`
[`parameter`](/parameter "wikilink")<uint32>` modusSeqB := `**`modus`**`(City/SeqB); result = 1`
[`parameter`](/parameter "wikilink")<uint32>` modusSeqC := `**`modus`**`(City/SeqC); result = 1`
[`parameter`](/parameter "wikilink")<uint32>` modusSeqD := `**`modus`**`(City/SeqD); result = 1`

|                    |                 |
|--------------------|-----------------|
| City/LifeStyleCode | City/Region_rel |
| 2                  | 0               |
| 0                  | 1               |
| 1                  | 2               |
| 0                  | 1               |
| 1                  | 3               |
| 1                  | null            |
| null               | 3               |

*domain City, nr of rows = 7*

|                        |
|------------------------|
| **modusLifeStyleCode** |
| **2**                  |
| **0**                  |
| **1**                  |
| **1**                  |
| **null**               |

*domain Region, nr of rows = 5*

## see also

-   [modus_weighted](/modus_weighted "wikilink")