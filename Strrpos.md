---
title: Strrpos
permalink: /Strrpos/
---

*[String functions](/String_functions "wikilink") strr(ight)pos(ition)*

## syntax

-   strrpos(*source*, *key*)

## description

The strrpos(*source*, *key*) function results in the **character offset
(position) of the first occurence of** the *key*
[argument](/argument "wikilink") value in the *source*
[argument](/argument "wikilink"), starting from the end of the string
value.

If no *key* value occurs as a substring in the *source*
[argument](/argument "wikilink"), the resulting value is
[null](/null "wikilink").

The strrpos function is [case
sensitive](https://en.wikipedia.org/wiki/Case_sensitivity).

## condition

The [domain unit](/domain_unit "wikilink") of both
[arguments](/argument "wikilink") must match or be
[void](/void "wikilink")
([literals](https://en.wikipedia.org/wiki/Literal_(computer_programming))
or [parameters](/parameter "wikilink") can be combined with [data
items](/data_item "wikilink") of any [domain](/domain_unit "wikilink")).

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<uint32>` strrposA (ADomain) := `**`strrpos`**`(A, 't');`

|                    |          |             |
|--------------------|----------|-------------|
| A                  |          | **strposA** |
| 'Test'             | **0**    |             |
| '88hallo99'        | **null** |             |
| '+)'               | **null** |             |
| 'twee woorden'     | **11**   |             |
| ' test met spatie' | **2**    |             |

*ADomain, nr of rows = 5*

## see also

-   [strpos](/strpos "wikilink")