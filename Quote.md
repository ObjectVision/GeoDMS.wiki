---
title: Quote
permalink: /Quote/
---

*[String functions](/String_functions "wikilink") quote*

## syntax

-   quote(*string_dataitem*)

## definition

quote(*string_dataitem*) **single quotes** the values of [data
item](/data_item "wikilink") *string_dataitem*.

## applies to

[data item](/data_item "wikilink") *string_dataitem* with string [value
type](/value_type "wikilink")

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<string>` quoteA (ADomain) := `**`quote`**`(A);`

|                    |                             |            |
|--------------------|-----------------------------|------------|
| A                  |                             | **quoteA** |
| 'Test'             | ''****Test****''            |            |
| '88hallo99'        | ''****88hallo99****''       |            |
| '+)'               | ''****+)****''              |            |
| 'twee woorden'     | ''****twee woorden****''    |            |
| ' test met spatie' | ''****test met spatie****'' |            |

*ADomain nr of rows = 5*

## see also

-   [unquote](/unquote "wikilink")
-   [dquote](/dquote "wikilink")