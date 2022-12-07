---
title: Left
permalink: /Left/
---

*[String functions](/String_functions "wikilink") left*

## syntax

-   left(*string_dataitem*, *length*)

## definition

left(*string_dataitem*, *length*) results in a **substring** of
*string_dataitem* with the number of characters of the *length*
[argument](/argument "wikilink"), starting from the **left** of the
*string_dataitem*.

## description

left(A, 3) is synonym for [substr](/substr "wikilink")(A, 0, 3).

## applies to

-   [data item](/data_item "wikilink") *string_dataitem* with string
    [value type](/value_type "wikilink")
-   [literal](https://en.wikipedia.org/wiki/Literal_(computer_programming))
    or [parameter](/parameter "wikilink") *length* with uint32 [value
    type](/value_type "wikilink")

## since version

7.155

## example

[`attribute`](/attribute "wikilink")<string>` leftA (ADomain) := `**`left`**`(A, 3);`

|                    |                 |           |
|--------------------|-----------------|-----------|
| A                  |                 | **leftA** |
| 'Test'             | **'Tes**'       |           |
| '88hallo99'        | **'88h**'       |           |
| '+)'               | ''''''**'+)''** |           |
| 'twee woorden'     | **'twe**'       |           |
| ' test met spatie' | ' **te**'       |           |

*ADomain, nr of rows = 5*

## see also

-   [right](/right "wikilink")
-   [substr](/substr "wikilink")