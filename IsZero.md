---
title: IsZero
permalink: /IsZero/
---

*[Predicates functions](/Predicates_functions "wikilink") IsZero*

## syntax

-   IsZero(*a*)

## definition

IsZero(*a*) results in a boolean [data item](/data_item "wikilink") with
values **True for zero and False for all other values** of [data
item](/data_item "wikilink") *a*.

## applies to

-   [data item](/data_item "wikilink") with Numeric [value
    type](/value_type "wikilink")

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<bool>` IsZero (ADomain) := `**`IsZero`**`(A);`

|            |           |             |
|------------|-----------|-------------|
| A(float32) |           | **IsZeroA** |
| 0          | **True**  |             |
| null       | **False** |             |
| 1000000    | **False** |             |
| -2.5       | **False** |             |
| 99.9       | **False** |             |

*ADomain, nr of rows = 5*

## see also

-   [IsPositive](/IsPositive "wikilink")
-   [IsNegative](/IsNegative "wikilink")