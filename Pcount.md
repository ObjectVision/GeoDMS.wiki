---
title: Pcount
permalink: /Pcount/
---

*[Aggregation functions](/Aggregation_functions "wikilink") pcount*

## syntax

-   pcount(*a*)
-   pcount_uint(8\|16\|32)(a)

## definition

-   pcount(a) is defined as the count of the number of entries of a
    [relation](/relation "wikilink") in the related
    [domain](/Domain_unit "wikilink"), so pcount(a) is a synonym for
    [count](/count "wikilink")(a, a).

## applies to

-   [attribute](/attribute "wikilink") *a* with uint2, uint4, uint8,
    uint16, uint32, spoint, ipoint or bool [value
    type](/value_type "wikilink")

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<uint32>` pcountReg (Region) := `**`pcount`**`(City/Region_rel);`

|                 |
|-----------------|
| City/Region_rel |
| 0               |
| 1               |
| 2               |
| 1               |
| 3               |
| null            |
| 3               |

*domain City, nr of rows = 7*


|               |
|---------------|
| **pcountReg** |
| **1**         |
| **2**         |
| **1**         |
| **2**         |
| **0**         |

*domain Region, nr of rows = 5*

## see also

-   [count](/count "wikilink")