---
title: Mul
permalink: /Mul/
---

*[Arithmetic functions](/Arithmetic_functions "wikilink") multiplication
(\*)*

## syntax

-   mul(*a*, *b*, ...)
-   *a* \* *b* \* ...

## definition

mul(*a*,*b*, ...) or *a* \* *b* \* ... results in the element-by-element
[**multiplication**](http://en.wikipedia.org/wiki/Multiplication) of
corresponding values of the [data items](/data_item "wikilink"): *a*,
*b*, ...

## applies to

[Data items](/data_item "wikilink") with Numeric or Point [value
type](/Value_Type "wikilink")

[Units](/unit "wikilink") with Numeric [value
type](/Value_Type "wikilink")

## conditions

1.  [Domain units](/Domain_unit "wikilink") of the
    [arguments](/argument "wikilink") must match or be
    [void](/void "wikilink")
    ([literals](http://en.wikipedia.org/wiki/Literal_(computer_programming))
    or [parameters](/parameter "wikilink") can be added to [data
    items](/data_item "wikilink") of any
    [domain](/domain_unit "wikilink")).
2.  [Arguments](/argument "wikilink") must have matching:
    -   [value type](/value_type "wikilink")

## since version

5.15

## example

`1`*`.`*` attribute`<float32>` mulABC (ADomain) := `**`mul`***`(`*`A, B, C`*`)`*`;    `
`2`*`.`*` attribute`<float32>` mulABC (ADomain) := A `**`*`**` B `**`*`**`C;`

|     |      |     |             |            |
|-----|------|-----|-------------|------------|
| A   | B    | C   |             | **mulABC** |
| 0   | 1    | 0   | **0**       |            |
| 1   | -1   | 1   | **-1**      |            |
| -2  | 2    | 4   | **-16**     |            |
| 3.6 | 1.44 | 7   | **36.29**   |            |
| 999 | 111  | -5  | **554,445** |            |

*ADomain, nr of rows = 5*