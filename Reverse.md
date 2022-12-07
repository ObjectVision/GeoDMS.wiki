---
title: Reverse
permalink: /Reverse/
---

*[Ordering functions](/Ordering_functions "wikilink") reverse*

## syntax

reverse(*a*)

## definition

reverse(a) reverses the sequence of the values of
[attribute](/attribute "wikilink") *a*. The function results in a new
[attribute](/attribute "wikilink") with the same
[values](/values_unit "wikilink") and [domain
unit](/domain_unit "wikilink") as [attribute](/attribute "wikilink") *a*
and with the values of [attribute](/attribute "wikilink") *a* in
reversed order.

## applies to

[attributes](/attribute "wikilink") with Numeric, Point or bool [value
type](/value_type "wikilink")

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<float32>` reverseA (ADomain) := `**`reverse`**`(A);`

|      |          |              |
|------|----------|--------------|
| A    |          | **reverseA** |
| 0    | **100**  |              |
| 1    | **null** |              |
| 2.5  | **0**    |              |
| -100 | **null** |              |
| 999  | **null** |              |
| null | **999**  |              |
| null | **-100** |              |
| 0    | **2.5**  |              |
| null | **1**    |              |
| 100  | **0**    |              |

*CDomain, nr of rows = 10*

## see also

-   [sort](/sort "wikilink")
-   [sort str](/sort_str "wikilink")