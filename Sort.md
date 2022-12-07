---
title: Sort
permalink: /Sort/
---

*[Ordering functions](/Ordering_functions "wikilink") Sort*

## syntax

-   sort(*a*)

## definition

The sort(*a*) function sorts a numeric, point or boolean
[attribute](/attribute "wikilink") in an numeric ascending order.

-   [Null](/Null "wikilink") values become the first elements in the
    resulting order
-   in boolean items False values are sorted before True values
-   in [two-dimensional](/Two-dimensional_domain "wikilink") [data
    item](/data_item "wikilink")s, the sort order is based on the first
    coordinate.

The [sort_str](/sort_str "wikilink") function sort string
[attributes](/attribute "wikilink") in alphabetic order.

## applies to

[attribute](/attribute "wikilink") with Numeric, Point or bool [value
type](/value_type "wikilink")

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<float32>` sortA (CDomain) := `**`sort`**`(A);`

|      |          |           |
|------|----------|-----------|
| A    |          | **sortA** |
| 0    | **null** |           |
| 1    | **null** |           |
| 2.5  | **null** |           |
| -100 | **-100** |           |
| 999  | **0**    |           |
| null | **0**    |           |
| null | **1**    |           |
| 0    | **2.5**  |           |
| null | **100**  |           |
| 100  | **999**  |           |

*CDomain, nr of rows = 10*

## see also

-   [sort str](/sort_str "wikilink")
-   [reverse](/reverse "wikilink")