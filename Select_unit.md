---
title: Select unit
permalink: /Select_unit/
---

*[Relational functions](/Relational_functions "wikilink") select_unit*

## syntax

-   select_unit(*condition*)

## definition

Like the [subset](/subset "wikilink") function, the
select_unit(*condition*) function results in a new
[uint32](/uint32 "wikilink") [domain unit](/domain_unit "wikilink") for
which the values of the *condition* [argument](/argument "wikilink") are
true.

The difference with the [subset](/subset "wikilink") function is that
the select_unit does not result in a generated subitem (*nr_OrgEntity*
for [subset](/subset "wikilink")).

This makes the select_unit function useful to apply on large [domain
units](/Domain_unit "wikilink") for which the *nr_OrgEntity* item could
use a substantial amount of memory.

## description

Use the [select_data](/select_data "wikilink") function to relate
[attributes](/attribute "wikilink") to the new
[domain](/domain_unit "wikilink"), see the example.

## applies to

-   *condition* must be a boolean [attribute](/attribute "wikilink") or
    [subexpression](/Subexpressions "wikilink") resulting in boolean
    values.

## since version

7.305

## example

[`unit`](/unit "wikilink")<uint32>` ZHCities := `**`select_unit`**`(City/RegionCode == 200)`
`{`
`    `[`attribute`](/attribute "wikilink")` `<string>` name := `[`select_data`](/select_data "wikilink")`(., City/RegionCode == 200, City/Name);`
`}`

|                 |           |
|-----------------|-----------|
| City/RegionCode | City/Name |
| 100             | Amsterdam |
| 200             | Rotterdam |
| 300             | Utrecht   |
| 200             | Den Haag  |
| 400             | Eindhoven |
| null            | Haarlem   |
| 400             | Tilburg   |

*domain City, nr of rows = 7*

|                   |
|-------------------|
| **ZHCities/name** |
| **Rotterdam**     |
| **Den Haag**      |

*domain**ZHCities**, nr of rows = 2*

## see also

-   [subset](/subset "wikilink")
-   [select_data](/select_data "wikilink")