---
title: IsNegative
permalink: /IsNegative/
---

*[Predicates functions](/Predicates_functions "wikilink") IsNegative*

## syntax

-   IsNegative(*a*)

## definition

IsNegative(*a*) results in a boolean [data item](/data_item "wikilink")
with values **True for negative and False for postive and zero values**
of [data item](/data_item "wikilink") *a*.

## applies to

-   [data item](/data_item "wikilink") with Numeric [value
    type](/value_type "wikilink")

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<bool>` IsNegative (ADomain) := `**`IsNegative`**`(A);`

|            |           |                 |
|------------|-----------|-----------------|
| A(float32) |           | **IsNegativeA** |
| 0          | **False** |                 |
| null       | **False** |                 |
| 1000000    | **False** |                 |
| -2.5       | **True**  |                 |
| 99.9       | **False** |                 |

*ADomain, nr of rows = 5*

## see also

-   [IsPositive](/IsPositive "wikilink")
-   [IsZero](/IsZero "wikilink")