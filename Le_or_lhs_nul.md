---
title: Le or lhs nul
permalink: /Le_or_lhs_nul/
---

*[Ordering functions](/Ordering_functions "wikilink") less than or
equals to or left side has null values*

## syntax

-   le_or_lhs_null(*a*, *b*)

## definition

le_or_lhs_null(*a*, *b*) results in a boolean [data
item](/data_item "wikilink") indicating if the values of [data
item](/data_item "wikilink") *a* are **less than** or equals the
corresponding values of [data item](/data_item "wikilink") *b* or if the
**values of [data item](/data_item "wikilink") a are null**.

## description

The comparison with missing values in [data item](/data_item "wikilink")
*a* results in the value True (except for null values in [data
item](/data_item "wikilink") *b*).

## applies to

[Data items](/data_item "wikilink") with Numeric, string or bool [value
type](/value_type "wikilink")

## conditions

1.  [Domain](/domain_unit "wikilink") of the
    [arguments](/argument "wikilink") must match or be
    [void](/void "wikilink")
    ([literals](https://en.wikipedia.org/wiki/Literal_(computer_programming))\]
    or [parameters](/parameter "wikilink") can be compared to [data
    items](/data_item "wikilink") of any
    [domain](/domain_unit "wikilink")).
2.  [Arguments](/argument "wikilink") must have matching:
    -   [value type](/value_type "wikilink")
    -   [metric](/metric "wikilink")

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<bool>` AltB (CDomain) := `**`le_or_lhs_null`**`(A, B);    `

|      |      |           |          |
|------|------|-----------|----------|
| A    | B    |           | **AltB** |
| 0    | 0    | **True**  |          |
| 1    | 2    | **True**  |          |
| 2.5  | 2.5  | **True**  |          |
| -100 | 100  | **True**  |          |
| 999  | -999 | **False** |          |
| null | 0    | **True**  |          |
| null | null | **False** |          |
| 0    | null | **False** |          |
| null | 100  | **True**  |          |
| 100  | null | **False** |          |

*CDomain, nr of rows = 10*

## see also

-   [less than or equals to](/le "wikilink") (\<=)