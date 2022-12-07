---
title: Sqrt
permalink: /Sqrt/
---

*[Arithmetic functions](/Arithmetic_functions "wikilink") square root
(√a)*

## syntax

-   sqrt(*a*)

## definition

sqrt(*a*) results in the [*square
root*](https://en.wikipedia.org/wiki/Square_root) of the values of [data
item](/data_item "wikilink") *a*, synonym with √*a*.

## description

The sqrt function results in null values for negative values in the
[argument](/argument "wikilink").

## applies to

[data item](/data_item "wikilink") or [unit](/unit "wikilink") with
Numeric [value type](/value_type "wikilink")

## since version

5.15

## example

`attribute`<float32>` sqrtA (ADomain) := `**`sqrt`**`(A);`

|     |           |           |
|-----|-----------|-----------|
| A   |           | **sqrtA** |
| 0   | **0**     |           |
| 1   | **1**     |           |
| -2  | **null**  |           |
| 3.6 | **1.897** |           |
| 999 | **31.6**  |           |

*ADomain, nr of rows = 5*