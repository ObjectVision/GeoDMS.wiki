---
title: Sqr
permalink: /Sqr/
---

*[Arithmetic functions](/Arithmetic_functions "wikilink") square number
(a<sup>2</sup>)*

## syntax

-   sqr(*a*)

## definition

sqr(*a*) results in the [**square
number**](https://en.wikipedia.org/wiki/Square_number) of the values of
[data item](/data_item "wikilink") *a*, synonym for *a*<sup>2</sup>.

## applies to

[Data item](/data_item "wikilink") or [unit](/unit "wikilink") with
Numeric [value type](/value_type "wikilink")

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<float32>` sqrA (ADomain) := `**`sqr`**`(A);`

|     |            |          |
|-----|------------|----------|
| A   |            | **sqrA** |
| 0   | **0**      |          |
| 1   | **1**      |          |
| -2  | **4**      |          |
| 3.6 | **12.96**  |          |
| 999 | **998001** |          |

*ADomain, nr of rows = 5*