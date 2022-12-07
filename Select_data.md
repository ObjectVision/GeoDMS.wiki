---
title: Select data
permalink: /Select_data/
---

*[Relational functions](/Relational_functions "wikilink") select_data*

## syntax

-   *select_data*([domain unit](/domain_unit "wikilink"), *condition*,
    [attribute](/attribute "wikilink"))

## definition

The select_data([domain unit](/domain_unit "wikilink"), condition, [data
item](/data_item "wikilink")) function results relates the
[*attribute*](/attribute "wikilink") [argument](/argument "wikilink") to
the [*domain unit*](/domain_unit "wikilink")
[argument](/argument "wikilink"), based on the *condition*
[argument](/argument "wikilink").

The select_data is usually used together with the [select
unit](/select_unit "wikilink") function. This [select
unit](/select_unit "wikilink") is used to make the [domain
unit](/domain_unit "wikilink").

## applies to

-   unit [domain unit](/domain_unit "wikilink") with [value
    type](/value_type "wikilink") [uint32](/uint32 "wikilink")
-   *condition* must be a boolean [attribute](/attribute "wikilink") or
    [subexpression](/Subexpressions "wikilink") resulting in boolean
    values.
-   [attribute](/attribute "wikilink"), an attribute that must have
    matching [value type](/value_type "wikilink") and
    [metric](/metric "wikilink") with the resulting attribute.

## since version

7.305

## example

[`unit`](/unit "wikilink")<uint32>` ZHCities := `[`select_unit`](/select_unit "wikilink")`(City/RegionCode == 200)`
`{`
`    `[`attribute`](/attribute "wikilink")` `<string>` name := `**`select_data`**`(., City/RegionCode == 200, City/Name);`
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
-   [select_unit](/select_unit "wikilink")