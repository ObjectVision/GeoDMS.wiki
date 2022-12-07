---
title: Logarithm
permalink: /Logarithm/
---

*[Transcendental functions](/Transcendental_functions "wikilink")
logarithm*

## syntax

-   log(*a*)

## definition

log(*a*) is defined as ln(a) or <sup>e</sup>log a ([**natural
logarithm**](https://en.wikipedia.org/wiki/Natural_logarithm)).

log(*a*) results in [null](/null "wikilink") values for negative or zero
values of [data item](/data_item "wikilink") *a*.

## applies to

-   [data item](/data_item "wikilink") with float32 or float64 [value
    type](/value_type "wikilink")

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<float32>` lnA (ADomain) := `**`log`**`(A);`

|     |          |         |
|-----|----------|---------|
| A   |          | **lnA** |
| 1   | **0**    |         |
| 2   | **0.69** |         |
| 3.5 | **1.25** |         |
| 5   | **1.61** |         |
| 10  | **2.30** |         |

*ADomain, nr of rows = 5*