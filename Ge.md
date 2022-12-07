---
title: Ge
permalink: /Ge/
---

*[Ordering functions](/Ordering_functions "wikilink") greater than or
equals to (>=)*

## syntax

1.  ge(*a*, *b*)
2.  *a* >= *b*

## definition

ge(*a*, *b*) or *a* \> *b* results in a boolean [data
item](/data_item "wikilink") indicating if the values of [data
item](/data_item "wikilink") *a* are **greater than or equal to** the
corresponding values of [data item](/data_item "wikilink") *b*.

## description

Each comparison with missing values results in the value false.

## applies to

[Data items](/data_item "wikilink") with Numeric, string or bool [value
type](/value_type "wikilink")

## conditions

1.  [Domain](/domain_unit "wikilink") of the
    [arguments](/argument "wikilink") must match or be
    [void](/void "wikilink")([literals](https://en.wikipedia.org/wiki/Literal_(computer_programming))\]
    or [parameters](/parameter "wikilink") can be compared to [data
    items](/data_item "wikilink") of any
    [domain](/domain_unit "wikilink")).
2.  [Arguments](/argument "wikilink") must have matching:
    -   [value type](/value_type "wikilink")
    -   [metric](/metric "wikilink")

## since version

5.15

## example

`1. `[`attribute`](/attribute "wikilink")<bool>` AgeB (CDomain) := `**`ge`**`(A, B);    `
`2. `[`attribute`](/attribute "wikilink")<bool>` AgeB (CDomain) := A `**`>=`**` B;`

|      |      |           |          |
|------|------|-----------|----------|
| A    | B    |           | **AgtB** |
| 0    | 0    | **True**  |          |
| 1    | 2    | **False** |          |
| 2.5  | 2.5  | **True**  |          |
| -100 | 100  | **False** |          |
| 999  | -999 | **True**  |          |
| null | 0    | **False** |          |
| null | null | **False** |          |
| 0    | null | **False** |          |
| null | 100  | **False** |          |
| 100  | null | **False** |          |

*CDomain, nr of rows = 10*

## see also

-   [greater than or equals to or right side has null
    values](/ge_or_rhs_null "wikilink")