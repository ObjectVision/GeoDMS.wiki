---
title: Lookup
permalink: /Lookup/
---

*[Relational functions](/Relational_functions "wikilink") lookup*

## syntax

-   lookup(*relation*, *values*)
-   *values*\[*relation*\]

## definition

lookup(*relation*,*values*) or *values*\[*relation*\] results in
a**[data item](/data_item "wikilink") with the values of the
[argument](/argument "wikilink") *values* for the
[domain](/domain_unit "wikilink") of the *relation*
[attribute](/attribute "wikilink")**.

The *relation* argument defines which values are looked up in the
[domain](/domain_unit "wikilink") of the *values*
[attribute](/attribute "wikilink").

The resulting data item has the same [values
unit](/values_unit "wikilink") as the *values*
[argument](/argument "wikilink") and the same [domain
unit](/domain_unit "wikilink") as the *relation*
[argument](/argument "wikilink").

## applies to

-   *relation*: [data item](/data_item "wikilink") with the [index
    numbers](/index_numbers "wikilink") of the [domain
    unit](/domain_unit "wikilink") of the *values*
    [attribute](/attribute "wikilink").
-   *values*: [attribute](/attribute "wikilink") with the requested
    values to be looked up.

## description

The [relation](/relation "wikilink") towards the [domain
unit](/domain_unit "wikilink") of [argument](/argument "wikilink")
*values* can de derived from any foreign key attribute with the
[rlookup](/rlookup "wikilink") function.

The [rjoin](/rjoin "wikilink") function can be used to relate on foreign
key [attributes](/attribute "wikilink"), without the explicit use of
[index numbers](/index_numbers "wikilink").

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<degrees>` LTemp (City) := `**`lookup`**`(City/Region_rel, Region/Temp); `
[`attribute`](/attribute "wikilink")<degrees>` LTemp (City) := Region/Temp`**`[`**`City/Region_rel`**`]`**`;`

|                 |          |           |
|-----------------|----------|-----------|
| City/Region_rel |          | **LTemp** |
| 0               | **12**   |           |
| 1               | **11**   |           |
| 2               | **null** |           |
| 1               | **11**   |           |
| 3               | **14**   |           |
| null            | **null** |           |
| 3               | **14**   |           |

*domain City, nr of rows = 7*

|             |
|-------------|
| Region/Temp |
| 12          |
| 11          |
| null        |
| 14          |
| 13          |

*domain Region, nr of rows = 5*

## see also

-   [rlookup](/rlookup "wikilink")
-   [rjoin](/rjoin "wikilink")