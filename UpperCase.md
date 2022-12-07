---
title: UpperCase
permalink: /UpperCase/
---

*[String functions](/String_functions "wikilink") UpperCase*

## syntax

-   UpperCase(*string_dataitem*)

## definition

UpperCase(*string_dataitem*) translates all lowercase characters of
[data item](/data_item "wikilink") *string_dataitem* to **uppercases**.

## applies to

[data item](/data_item "wikilink") *string_dataitem* with string [value
type](/value_type "wikilink")

## since version

5.90

## example

[`attribute`](/attribute "wikilink")<string>` UpperCaseA (ADomain) := `**`UpperCase`**`(A); `

|                    |                        |                |
|--------------------|------------------------|----------------|
| A                  |                        | **UpperCaseA** |
| 'Test'             | **'TEST**'             |                |
| '88hallo99'        | **'88HALLO99**'        |                |
| '+)'               | **'+)**'               |                |
| 'twee woorden'     | **'TWEE WOORDEN**'     |                |
| ' test met spatie' | **' TEST MET SPATIE**' |                |

*ADomain, nr of rows = 5*

## see also

-   [LowerCase](/LowerCase "wikilink")