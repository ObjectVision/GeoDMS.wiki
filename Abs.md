---
title: Abs
permalink: /Abs/
---

*[Arithmetic functions](/Arithmetic_functions "wikilink") absolute (\|
\|)*

## syntax

-   abs(*a*)

## defintion

abs(*a*) results in the [**absolute
values**](https://en.wikipedia.org/wiki/Absolute_value) (\|*a*\|) of
[data item](/data_item "wikilink") *a*, meaning *a* if *a* \>= 0 and
-*a* if *a* \< 0.

## applies to

[Data item](/data_item "wikilink") with int8, int16, int32, float32 or
float64 [value type](/value_type "wikilink")

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<float32>` absA (ADomain) := `**`abs`**`(A);`

|     |         |          |
|-----|---------|----------|
| A   |         | **absA** |
| 0   | **0**   |          |
| 1   | **1**   |          |
| -2  | **2**   |          |
| 3.6 | **3.6** |          |
| 999 | **999** |          |

*ADomain, nr of rows = 5*