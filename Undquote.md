---
title: Undquote
permalink: /Undquote/
---

*[String functions](/String_functions "wikilink") und(ouble)quote*

## syntax

-   undquote(*string_dataitem*)

## definition

undquote(*string_dataitem*) **removes double quotes** from the values of
[data item](/data_item "wikilink") *string_dataitem*.

## applies to

[data item](/data_item "wikilink") *string_dataitem* with string [value
type](/value_type "wikilink")

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<string>` undquoteA (ADomain) := `**`undquote`**`(A);`

|                      |                        |              |
|----------------------|------------------------|--------------|
| A                    |                        | **unquoteA** |
| '"Test"'             | **'Test**'             |              |
| '"88hallo99"'        | **'88hallo99**'        |              |
| '"+)"'               | **'+)**'               |              |
| '"twee woorden"'     | **'twee woorden**'     |              |
| '" test met spatie"' | **' test met spatie**' |              |

*ADomain, nr of rows = 5*

## see also

-   [dquote](/dquote "wikilink")
-   [unquote](/unquote "wikilink")