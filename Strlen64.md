---
title: Strlen64
permalink: /Strlen64/
---

*[String functions](/String_functions "wikilink") strlen(gth)64*

## syntax

-   strlen64(*string_dataitem*)

## definition

strlen64(*string_dataitem*) results in an uint64 [data
item](/data_item "wikilink") with the **length of each string value** of
[argument](/argument "wikilink") *string_dataitem*.

## applies to

[data item](/data_item "wikilink") *string_dataitem* with string [value
type](/value_type "wikilink")

## since version

7.184

## example

[`attribute`](/attribute "wikilink")<uint32>` strlen64A (ADomain) := `**`strlen64`**`(A);`

|                    |        |               |
|--------------------|--------|---------------|
| A                  |        | **strlen64A** |
| 'Test'             | **4**  |               |
| '88hallo99'        | **9**  |               |
| '+)'               | **2**  |               |
| 'twee woorden'     | **12** |               |
| ' test met spatie' | **16** |               |

*ADomain, nr of rows = 5*

## **see also**

-   [strlen](/strlen "wikilink")