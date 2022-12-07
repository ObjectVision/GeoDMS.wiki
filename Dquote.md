---
title: Dquote
permalink: /Dquote/
---

*[String functions](/String_functions "wikilink") d(ouble)quote*

## syntax

-   dquote(*string_dataitem*)

## definition

dquote(*string_dataitem*) **double quotes** the values of [data
item](/data_item "wikilink") *string_dataitem*.

## applies to

[data item](/data_item "wikilink") *string_dataitem* with string [value
type](/value_type "wikilink")

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<string>` dquoteA (ADomain) := `**`dquote`**`(A);`

|                    |                          |             |
|--------------------|--------------------------|-------------|
| A                  |                          | **dquoteA** |
| 'Test'             | **'"Test"**'             |             |
| '88hallo99'        | **'"88hallo99"**'        |             |
| '+)'               | **'"+)"**'               |             |
| 'twee woorden'     | **'"twee woorden"**'     |             |
| ' test met spatie' | **'" test met spatie"**' |             |

*ADomain, nr of rows = 5*

## see also

-   [quote](/quote "wikilink")
-   [undquote](/undquote "wikilink")