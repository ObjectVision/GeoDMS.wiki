---
title: LowerCase
permalink: /LowerCase/
---

*[String functions](/String_functions "wikilink") LowerCase*

## syntax

-   LowerCase(*string_dataitem*)

## definition

LowerCase(*string_dataitem*) translates all uppercase characters of
[data item](/data_item "wikilink") *string_dataitem* to **lowercases**.

## applies to

[data item](/data_item "wikilink") *string_dataitem* with string [value
type](/value_type "wikilink")

## since version

5.90

## example

[`attribute`](/attribute "wikilink")<string>` LowerCaseA (ADomain) := `**`LowerCase`**`(A); `

|                    |                        |                |
|--------------------|------------------------|----------------|
| A                  |                        | **LowerCaseA** |
| 'Test'             | **'test**'             |                |
| '88hallo99'        | **'88hallo99**'        |                |
| '+)'               | **'+)**'               |                |
| 'twee woorden'     | **'twee woorden**'     |                |
| ' test met spatie' | **' test met spatie**' |                |

*ADomain, nr of rows = 5*

## see also

-   [UpperCase](/UpperCase "wikilink")