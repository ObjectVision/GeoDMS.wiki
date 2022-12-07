---
title: Unique
permalink: /Unique/
---

*[Relational functions](/Relational_functions "wikilink") unique*

## syntax

-   unique(*a*)

## definition

unique(*a*) results in a new uint32 [domain
unit](/domain_unit "wikilink") with the **unique occurences** of
[attribute](/attribute "wikilink") *a*.

## description

The unique function generates a [subitem](/subitem "wikilink"), named
*Values*. This [data item](/data_item "wikilink") contains the unique
occurences of [attribute](/attribute "wikilink") *a*, sorted ascending.

The *Values* [data item](/data_item "wikilink") can be used in a
[lookup](/lookup "wikilink") (in case attribute a is a relation) or a
[rjoin](/rjoin "wikilink") function, to relate
[attributes](/attribute "wikilink") to the new [domain
unit](/domain_unit "wikilink"), see the example.

## applies to

-   [attribute](/attribute "wikilink") *a* with Numeric, Point, uint2,
    uint4, bool or string value type

## since version

5.15

## example

[`unit`](/unit "wikilink")<uint32>` Region := `**`unique`**`(City/RegionCode)`
`{`
`   `[`attribute`](/attribute "wikilink")<string>` name := rjoin(Values, City/RegionCode, City/RegionName);`
`}`

|                 |                 |
|-----------------|-----------------|
| City/RegionCode | City/RegionName |
| 100             | Noord Holland   |
| 200             | Zuid Holland    |
| 300             | Utrecht         |
| 200             | Zuid Holland    |
| 400             | Noord Brabant   |
| null            | null            |
| 400             | null            |

*domain City, nr of rows = 7*

|                   |               |
|-------------------|---------------|
| **Region/Values** | Region/name   |
| **100**           | Noord Holland |
| **200**           | Zuid Holland  |
| **300**           | Utrecht       |
| **400**           | Noord Brabant |
| **null**          | null          |

*domain**Region**, nr of rows = 5*