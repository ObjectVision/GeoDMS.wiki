---
title: Mod
permalink: /Mod/
---

*[Arithmetic functions](/Arithmetic_functions "wikilink") modulo (%)*

## syntax

-   mod(*a*, *b*)
-   *a* % *b*

## definition

mod(*a*, *b*) or *a* % *b* is defined as *a*
[**modulo**](https://en.wikipedia.org/wiki/Modulo_operation) *b*. The
function results in the element-by-element remainder of division of the
values of [data item](/data_item "wikilink") *a* by the corresponding
values of [data item](/data_item "wikilink") *b*.

## applies to

[Data items](/data_item "wikilink") with Numeric [value
type](/value_type "wikilink")

## conditions

1.  [Domain](/domain_unit "wikilink") of the
    [arguments](/argument "wikilink") must match or be
    [void](/void "wikilink")
    ([literals](https://en.wikipedia.org/wiki/Literal_(computer_programming))
    or [parameters](/parameter "wikilink") can be calculated with [data
    items](/data_item "wikilink") of any
    [domain](/domain_unit "wikilink")).
2.  [Arguments](/argument "wikilink") must have matching:
    -   [value type](/value_type "wikilink")

## since version

5.15

## example

`1. `[`attribute`](/attribute "wikilink")<float32>` AmodB (ADomain) := `**`mod`**`(A, B);    `
`2. `[`attribute`](/attribute "wikilink")<float32>` AmodB (ADomain) := A `**`%`**` B;`

|     |     |        |           |
|-----|-----|--------|-----------|
| A   | B   |        | **AmodB** |
| 0   | 1   | **0**  |           |
| 1   | 1   | **0**  |           |
| 4   | 2   | **0**  |           |
| 7   | 3   | **1**  |           |
| -5  | -2  | **-1** |           |

*ADomain, nr of rows = 5*