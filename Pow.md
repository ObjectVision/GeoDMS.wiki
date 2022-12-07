---
title: Pow
permalink: /Pow/
---

*[Arithmetic functions](/Arithmetic_functions "wikilink") power (^)*

## syntax

-   pow(*base*, *exp*)
-   *base*^*exp*

## definition

pow(*base*, *exp*) or *base*^*exp* results in the element-by-element
[**exponentiation**](https://en.wikipedia.org/wiki/Exponentiation) of
the base values of [data item](/data_item "wikilink") *base* to the
corresponding exponent values of [data item](/data_item "wikilink")
*exp*.

## description

The power operator can not (yet) be used associative,
[expressions](/expression "wikilink") as: a^b^c are not allowed, use
(a^b)^c instead.

## applies to

[Data items](/data_item "wikilink") with float32 or float 64 [value
type](/value_type "wikilink")

## conditions

1.  [Domain](/domain_unit "wikilink") of the
    [arguments](/argument "wikilink") must match or be
    [void](/void "wikilink")
    ([literals](https://en.wikipedia.org/wiki/Literal_(mathematical_logic))\]
    or [parameters](/parameter "wikilink") can be calculated with [data
    items](/data_item "wikilink") of any
    [domain](/domain_unit "wikilink")).
2.  [Arguments](/argument "wikilink") must have matching:
    -   [value type](/value_type "wikilink")

## since version

5.15

## example

`1. `[`attribute`](/attribute "wikilink")<float32>` powAB (ADomain) := `**`pow`**`(A, B);    `
`2. `[`attribute`](/attribute "wikilink")<float32>` powAB (ADomain) := A`**`^`**`B;`

|     |     |          |           |
|-----|-----|----------|-----------|
| A   | B   |          | **powAB** |
| 0   | 1   | **0**    |           |
| 1   | 1   | **1**    |           |
| 4   | 2   | **16**   |           |
| 7   | 3   | **343**  |           |
| -5  | -2  | **0.04** |           |

*ADomain, nr of rows = 5*