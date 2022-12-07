---
title: IsPositive
permalink: /IsPositive/
---

*[Predicates functions](/Predicates_functions "wikilink") IsPositive*

## syntax

-   IsPositive(*a*)

## definition

IsPositive(*a*) results in a boolean [data item](/data_item "wikilink")
with values **True for positive and False for negative and zero values**
of [data item](/data_item "wikilink") *a*.

## applies to

-   [data item](/data_item "wikilink") with Numeric [value
    type](/value_type "wikilink")

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<bool>` IsPositive (ADomain) := `**`IsPositive`**`(A);`

|            |           |                 |
|------------|-----------|-----------------|
| A(float32) |           | **IsPositiveA** |
| 0          | **False** |                 |
| null       | **False** |                 |
| 1000000    | **True**  |                 |
| -2.5       | **False** |                 |
| 99.9       | **True**  |                 |

*ADomain, nr of rows = 5*

## see also

-   [IsNegative](/IsNegative "wikilink")
-   [IsZero](/IsZero "wikilink")