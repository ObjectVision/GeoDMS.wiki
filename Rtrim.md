---
title: Rtrim
permalink: /Rtrim/
---

*[String functions](/String_functions "wikilink") rtrim*

## syntax

-   rtrim(*string_dataitem*)

## definition

rtrim(*string_dataitem*) **removes space characters** after the last non
space character in *string_dataitem*.

## applies to

[data item](/data_item "wikilink") *string_dataitem* with string [value
type](/value_type "wikilink")

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<string>` rtrimA (ADomain) := `**`rtrim`**`(A);`

|                    |                        |            |
|--------------------|------------------------|------------|
| A                  |                        | **rtrimA** |
| 'Test '            | **'Test**'             |            |
| '88hallo99'        | **'88hallo99**'        |            |
| '+)'               | **'+)**'               |            |
| 'twee woorden'     | **'twee woorden**'     |            |
| ' test met spatie' | ' **test met spatie**' |            |

*ADomain, nr of rows = 5*

## see also

-   [trim](/trim "wikilink")
-   [ltrim](/ltrim "wikilink")