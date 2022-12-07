---
title: Add
permalink: /Add/
---

*[Arithmetic functions](/Arithmetic_functions "wikilink") addition (+)*

## syntax

-   add(*a, b, ...*) or add_list(*a, b, ...*)
-   *a* + *b* + ...

## definition

add(*a, b, ...*) or *a* + *b* + ... results in the element-by-element
[**addition**](http://en.wikipedia.org/wiki/Addition) of corresponding
values of the [data items](/data_item "wikilink"): *a*, *b*, ... ..
add_list is a synonym for add.*
*

## applies to

[Data items](/data_item "wikilink") with Numeric, Point, or String
[value type](/Value_Type "wikilink")

## conditions

1.  [Domain units](/Domain_unit "wikilink") of the
    [arguments](/argument "wikilink") must match or be
    [void](/void "wikilink")
    <span style="line-height: 20px">([literals](http://en.wikipedia.org/wiki/Literal_(computer_programming))
    or [parameters](/parameter "wikilink") can be added to [data
    items](/data_item "wikilink") of any
    [domain](/domain_unit "wikilink")).
2.  [Arguments](/argument "wikilink") must have matching:
    -   [value type](/Value_Type "wikilink")
    -   [metric](/metric "wikilink")

## since version

5.15

## example

`1. `[`attribute`](/attribute "wikilink")<float32>` addABC (ADomain) := `**`add(`**`A, B, C`**`)`**`;`
`2. `[`attribute`](/attribute "wikilink")<float32>` addABC (ADomain) := A `**`+`**` B `**`+`**` C;`

|     |      |     |           |            |
|-----|------|-----|-----------|------------|
| A   | B    | C   |           | **addABC** |
| 0   | 1    | 0   | **1**     |            |
| 1   | -1   | 1   | **1**     |            |
| -2  | 2    | 4   | **4**     |            |
| 3.6 | 1.44 | 7   | **12.04** |            |
| 999 | 111  | -5  | **1105**  |            |

*ADomain, nr of rows = 5*

## see also

-   [string concatenation](/concatenation_(+) "wikilink")
-   [add polygon](/Add_(union) "wikilink")