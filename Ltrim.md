---
title: Ltrim
permalink: /Ltrim/
---

*[String functions](/String_functions "wikilink") ltrim*

## syntax

-   ltrim(*string_dataitem*)

## definition

ltrim(*string_dataitem*) **removes space characters** before the first
non space character in *string_dataitem*.

## applies to

[data item](/data_item "wikilink") *string_dataitem* with string [value
type](/value_type "wikilink")

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<string>` ltrimA (ADomain) := `**`ltrim`**`(A);`

|                    |                       |            |
|--------------------|-----------------------|------------|
| A                  |                       | **ltrimA** |
| 'Test'             | **'Test**'            |            |
| '88hallo99'        | **'88hallo99**'       |            |
| '+)'               | **'+)**'              |            |
| 'twee woorden'     | **'twee woorden**'    |            |
| ' test met spatie' | **'test met spatie**' |            |

*ADomain, nr of rows = 5*

## see also

-   [trim](/trim "wikilink")
-   [rtrim](/rtrim "wikilink")