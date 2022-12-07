---
title: Gt
permalink: /Gt/
---

[Ordering functions](/Ordering_functions "wikilink") greater than (>)

## syntax

1.  gt(*a*, *b*)
2.  *a* > *b*

## definition

gt(*a*, *b*) or *a* \> *b* results in a boolean [data
item](/data_item "wikilink") indicating if the values of [data
item](/data_item "wikilink") *a* are **greater than** the corresponding
values of [data item](/data_item "wikilink") *b*.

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

`1. `[`attribute`](/attribute "wikilink")<bool>` AgtB (CDomain) := `**`gt`**`(A, B);    `
`2. `[`attribute`](/attribute "wikilink")<bool>` AgtB (CDomain) := A `**`>`**` B;`

|      |      |           |          |
|------|------|-----------|----------|
| A    | B    |           | **AgtB** |
| 0    | 0    | **False** |          |
| 1    | 2    | **False** |          |
| 2.5  | 2.5  | **False** |          |
| -100 | 100  | **False** |          |
| 999  | -999 | **True**  |          |
| null | 0    | **False** |          |
| null | null | **False** |          |
| 0    | null | **False** |          |
| null | 100  | **False** |          |
| 100  | null | **False** |          |

*CDomain, nr of rows = 10*

## see also

-   [greater than or right side has null
    values](/gt_or_rhs_null "wikilink")