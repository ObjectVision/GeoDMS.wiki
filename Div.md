---
title: Div
permalink: /Div/
---

*[Arithmetic functions](/Arithmetic_functions "wikilink") divide (/)*

## syntax

-   div(*a*, *b*)
-   *a* / *b*

## definition

div(*a*, *b*) or a / b results in the element-by-element
[**division**](http://en.wikipedia.org/wiki/Division_(mathematics)) of
the values of [data item](/data_item "wikilink") *a* by the
corresponding values of [data item](/data_item "wikilink") *b*. The
resulting [metric](/metric "wikilink") of the [values
unit](/values_unit "wikilink") is the
[quotient](http://en.wikipedia.org/wiki/Quotient) of the
[metric](/metric "wikilink") of the [arguments](/argument "wikilink").

## description

A division by zero results in an undefined ([null](/null "wikilink"))
value.

## applies to

[Data items](/data_item "wikilink") with Numeric or Point [value
type](/value_type "wikilink")

[Units](/unit "wikilink") with Numeric [value
type](/value_type "wikilink")

## conditions

1.  [Domain units](/Domain_unit "wikilink") of the
    [arguments](/argument "wikilink") must match or be
    [void](/void "wikilink")
    <span style="line-height: 20px">([literals](http://en.wikipedia.org/wiki/Literal_(computer_programming))
    or [parameters](/parameter "wikilink") can be divided by [data
    items](/data_item "wikilink") of any
    [domain](/domain_unit "wikilink")).</span>
2.  [Arguments](/argument "wikilink") must have matching:
    -   [value type](/value_type "wikilink")

## since version

5.15

## example

`1. attribute`<float32>` divAB (ADomain) := `**`div`***`(`*`A, B`*`)`*`;    `
`2. attribute`<float32>` divAB (ADomain) := A `**`/`**`B;`

|     |      |         |           |
|-----|------|---------|-----------|
| A   | B    |         | **divAB** |
| 0   | 1    | **0**   |           |
| 1   | -1   | **-1**  |           |
| -2  | 2    | **-1**  |           |
| 3.6 | 1.44 | **2.5** |           |
| 999 | 111  | **9**   |           |

*ADomain, nr of rows = 5*