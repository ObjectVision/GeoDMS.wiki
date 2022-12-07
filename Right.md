---
title: Right
permalink: /Right/
---

*[String functions](/String_functions "wikilink") right*

## syntax

-   right(*string_dataitem*, *length*)

## definition

right(*string_dataitem*, *length*) results in a **substring** of
*string_dataitem* with the number of characters of the *length*
[argument](/argument "wikilink"), starting from the **right** of the
*string_dataitem*.

## description

right(A, 3) is synonym for [substr](/substr "wikilink")(A,
[strlen](/strlen "wikilink")(A) - 3, 3).

## applies to

-   [data item](/data_item "wikilink") *string_dataitem* with string
    [value type](/value_type "wikilink")
-   [literal](https://en.wikipedia.org/wiki/Literal_(computer_programming))
    or [parameter](/parameter "wikilink") *length* with uint32 [value
    type](/value_type "wikilink")

## since version

7.155

## example

[`attribute`](/attribute "wikilink")<string>` rightA (ADomain) := `**`right`**`(A, 3);`

|                    |                 |            |
|--------------------|-----------------|------------|
| A                  |                 | **rightA** |
| 'Test'             | **'est**'       |            |
| '88hallo99'        | **'099**'       |            |
| '+)'               | ''''''**'+)''** |            |
| 'twee woorden'     | **'den**'       |            |
| ' test met spatie' | **'tie**'       |            |

*ADomain, nr of rows = 5*

## see also

-   [left](/left "wikilink")
-   [substr](/substr "wikilink")