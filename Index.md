---
title: Index
permalink: /Index/
---

*[Relational functions](/Relational_functions "wikilink") index*

## syntax

-   index(*a*)

## definition

index(*a*) results in an index [attribute](/attribute "wikilink") based
on the **sort order of the values in [attribute](/attribute "wikilink")
*a***.

If two values are identical in [attribute](/attribute "wikilink") *a*,
the first occurring value receives the lowest [index
number](/index_numbers "wikilink").

## applies to

-   [attribute](/attribute "wikilink") *a* with Numeric, Point, uint2,
    uint4, bool or string [value type](/value_type "wikilink")

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<Region>` indexTemp (Region) := `**`index`**`(Temperature)`

|             |       |               |
|-------------|-------|---------------|
| Temperature |       | **indexTemp** |
| 12          | **3** |               |
| 11          | **6** |               |
| null        | **2** |               |
| 11          | **4** |               |
| 14          | **1** |               |
| null        | **5** |               |
| 14          | **7** |               |

*domain Region, nr of rows = 7*