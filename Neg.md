---
title: Neg
permalink: /Neg/
---

*[Arithmetic functions](/Arithmetic_functions "wikilink") negative (-)*

## syntax

-   neg(*a*)
-   \- *a*

## definition

neg(*a*) or - *a* results in the **negative** values of [data
item](/data_item "wikilink") *a*.

## applies to

[Data item](/data_item "wikilink") or [unit](/unit "wikilink") with
Numeric [value type](/value_type "wikilink")

## since version

5.15

## example

`1. `[`attribute`](/attribute "wikilink")<float32>` negA (ADomain) := `**`neg`**`(A);`
`2. `[`attribute`](/attribute "wikilink")<float32>` negA (ADomain) := `**`-`**` A;`

|     |          |          |
|-----|----------|----------|
| A   |          | **negA** |
| 0   | **0**    |          |
| 1   | **-1**   |          |
| -2  | **2**    |          |
| 3.6 | **-3.6** |          |
| 999 | **-999** |          |

*ADomain, nr of rows = 5*

## see also

-   [sub](/sub "wikilink")