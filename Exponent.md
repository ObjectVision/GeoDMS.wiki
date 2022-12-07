---
title: Exponent
permalink: /Exponent/
---

*[Transcendental functions](/Transcendental_functions "wikilink")
exp(onent)*

## syntax

-   exp(*exponent*)

## definition

exp(*exponent*) is defined as
[**e**](https://en.wikipedia.org/wiki/E_(mathematical_constant))<sup>**exponent**</sup>.

exp(*exponent*) results in [null](/null "wikilink") values for the
values of [data item](/data_item "wikilink") *exponent* for which the
exp(onent) results are outside the scope of the [value
type](/value_type "wikilink") (e.g. values above 88 for items of [value
type](/value_type "wikilink") float32).

## applies to

-   [data item](/data_item "wikilink") with float32 or float64 [value
    type](/value_type "wikilink")

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<float32>` expA (ADomain) := `**`exp`**`(A);`

|     |              |          |
|-----|--------------|----------|
| A   |              | **expA** |
| 1   | **2.71**     |          |
| 2   | **7.39**     |          |
| 3.5 | **33.12**    |          |
| 5   | **148.41**   |          |
| 10  | **22026.46** |          |

*ADomain, nr of rows = 5*