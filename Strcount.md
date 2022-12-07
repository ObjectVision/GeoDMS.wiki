---
title: Strcount
permalink: /Strcount/
---

*[String functions](/String_functions "wikilink") strcount*

## syntax

-   strcount(*source*, *key*)

## definition

strcount(*source*, *key*) results in a uint32 [data
item](/data_item "wikilink") with the **number of occurences** of the
substring *key* in the [argument](/argument "wikilink") *source*.

## description

The strcount function is [case
sensitive](https://en.wikipedia.org/wiki/Case_sensitivity).

## applies to

[data item](/data_item "wikilink") *source* and *key* with string [value
type](/value_type "wikilink")

## conditions

The [domain unit](/domain_unit "wikilink") of both
[arguments](/argument "wikilink") must match or be
[void](/void "wikilink")
([literal](https://en.wikipedia.org/wiki/Literal_(computer_programming))s
or [parameters](/parameter "wikilink") can be compared to [data
items](/data_item "wikilink") of any [domain](/domain_unit "wikilink")).

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<uint32>` strcountA (ADomain) := `**`strcount`**`(A, 't');`

|                    |       |               |
|--------------------|-------|---------------|
| A                  |       | **strcountA** |
| 'Test'             | **1** |               |
| '88hallo99'        | **0** |               |
| '+)'               | **0** |               |
| 'twee woorden'     | **1** |               |
| ' test met spatie' | **4** |               |

*ADomain, nr of rows = 5*