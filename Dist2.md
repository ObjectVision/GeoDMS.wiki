---
title: Dist2
permalink: /Dist2/
---

*[Grid functions](/Grid_functions "wikilink") dist2*

## syntax

-   dist2(*point_data_item*, *valuesunit*)

## definition

dist2(*point_data_item*, *valuesunit*) results in a new
[attribute](/attribute "wikilink") of a [grid
domain](/Grid_Domain "wikilink") with the **distances** to the
*point_data_item* [argument](/argument "wikilink").

The *valuesunit* [argument](/argument "wikilink") is the [values
unit](/values_unit "wikilink") of the resulting
[attribute](/attribute "wikilink").

## description

The dist2 function is mainly used in the configuration of a
[kernel](/kernel "wikilink"), used for
[potential](/Potential_with_kernel "wikilink") calculations.

## applies to

-   [data item](/data_item "wikilink"), usually a
    [parameter](/parameter "wikilink"), *point_data_item* with Point
    [value type](/value_type "wikilink")
-   [unit](/unit "wikilink") *valuesunit* with numeric value type

## since version

5.15

## example

[`unit`](/unit "wikilink")<spoint>` pot3Range: range = "[{-1, -1}, {2, 2})" `
`{ `
`   `[`attribute`](/attribute "wikilink")<uint32>` distMatr := `**`dist2`**`(point(0s, 0s, pot3Range), uint32);`
`}`

|                        |
|------------------------|
| **pot3Range/distMatr** |
| **2**                  |
| **1**                  |
| **2**                  |

*domain pot3Range, nr of rows = 3, nr of cols = 3*