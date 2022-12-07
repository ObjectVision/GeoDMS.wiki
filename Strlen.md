---
title: Strlen
permalink: /Strlen/
---

*[String functions](/String_functions "wikilink") strlen(gth)*

## syntax

-   strlen(*string_dataitem*)

## definition

strlen(*string_dataitem*) results in an uint32 [data
item](/data_item "wikilink") with the **length of each string value** of
[argument](/argument "wikilink") *string_dataitem*.

## applies to

[data item](/data_item "wikilink") *string_dataitem* with string [value
type](/value_type "wikilink")

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<uint32>` strlenA (ADomain) := `**`strlen`**`(A);`

|                    |        |             |
|--------------------|--------|-------------|
| A                  |        | **strlenA** |
| 'Test'             | **4**  |             |
| '88hallo99'        | **9**  |             |
| '+)'               | **2**  |             |
| 'twee woorden'     | **12** |             |
| ' test met spatie' | **16** |             |

*ADomain, nr of rows = 5*

## see also

-   [strlen64](/strlen64 "wikilink")