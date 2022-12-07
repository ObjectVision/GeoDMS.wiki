---
title: Unquote
permalink: /Unquote/
---

*[String functions](/String_functions "wikilink") unquote*

## syntax

-   unquote(*string_dataitem*)

## definition

unquote(*string_dataitem*) **removes single quotes** from the values of
[data item](/data_item "wikilink") *string_dataitem*.

## applies to

[data item](/data_item "wikilink") *string_dataitem* with string [value
type](/value_type "wikilink")

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<string>` unquoteA (ADomain) := `**`unquote`**`(A);`

|                          |                        |              |
|--------------------------|------------------------|--------------|
| A                        |                        | **unquoteA** |
| ***'Test***'             | **'Test**'             |              |
| ***'88hallo99***'        | **'88hallo99**'        |              |
| ***'+)***'               | **'+)**'               |              |
| ***'twee woorden***'     | **'twee woorden**'     |              |
| ***' test met spatie***' | **' test met spatie**' |              |

*ADomain nr of rows = 5*

## see also

-   [quote](/quote "wikilink")
-   [undquote](/undquote "wikilink")