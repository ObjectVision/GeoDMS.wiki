---
title: Trim
permalink: /Trim/
---

*[String functions](/String_functions "wikilink") trim*

## syntax

-   trim(*string_dataitem*)

## definition

trim(*string_dataitem*) **removes space characters** before the first
and after the last non space character in *string_dataitem*.

## applies to

[data item](/data_item "wikilink") *string_dataitem* with string [value
type](/value_type "wikilink")

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<string>` trimA (ADomain) := `**`trim`**`(A);`

|                    |                       |           |
|--------------------|-----------------------|-----------|
| A                  |                       | **trimA** |
| 'Test'             | **'Test**'            |           |
| '88hallo99'        | **'88hallo99**'       |           |
| '+)'               | **'+)**'              |           |
| 'twee woorden'     | **'twee woorden**'    |           |
| ' test met spatie' | **'test met spatie**' |           |

*ADomain, nr of rows = 5*

## see also

-   [ltrim](/ltrim "wikilink")
-   [rtrim](/rtrim "wikilink")