---
title: Eq or both null
permalink: /Eq_or_both_null/
---

[Ordering functions](/Ordering_functions "wikilink") equals or both
values null

## syntax

-   eq_or_both_null(*a*, *b*)

## definition

eq_or_both_null(*a*, *b*) results in a boolean [data
item](/data_item "wikilink") indicating if the values of [data
item](/data_item "wikilink") *a* are **equal to** the corresponding
values of [data item](/data_item "wikilink") *b* **or if both
corresponding values are null**.

## description

The comparison between two missing values (null == null) results in the
value True.

## applies to

[Data items](/data_item "wikilink") with Numeric, Point, string or bool
[value type](/value_type "wikilink")

## conditions

1.  [Domain](/domain_unit "wikilink") of the
    [arguments](/argument "wikilink") must match or be
    [void](/void "wikilink")
    ([1](https://en.wikipedia.org/wiki/Literal_(computer_programming)%7Cliterals)
    or [parameters](/parameter "wikilink") can be compared to [data
    items](/data_item "wikilink") of any
    [domain](/domain_unit "wikilink")).
2.  [Arguments](/argument "wikilink") must have matching:
    -   [value type](/value_type "wikilink")
    -   [metric](/metric "wikilink")

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<bool>` AisB (CDomain) := `**`eq_or_both_null`**`(A, B);`

|      |      |           |          |
|------|------|-----------|----------|
| A    | B    |           | **AisB** |
| 0    | 0    | **True**  |          |
| 1    | 2    | **False** |          |
| 2.5  | 2.5  | **True**  |          |
| -100 | 100  | **False** |          |
| 999  | -999 | **False** |          |
| null | 0    | **False** |          |
| null | null | **True**  |          |
| 0    | null | **False** |          |
| null | 100  | **False** |          |
| 100  | null | **False** |          |

*CDomain, nr of rows = 10*

## see also

-   [eq](/eq "wikilink")