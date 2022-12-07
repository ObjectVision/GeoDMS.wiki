---
title: Substr
permalink: /Substr/
---

*[String functions](/String_functions "wikilink") substr(ing)*

## syntax

1.  substr(*string_dataitem*, *startposition*, *length*)
2.  substr(*string_dataitem*, *startposition*)

## definition

1.  substr(*string_dataitem*, *startposition*, *length*) results in a
    **substring** of *string_dataitem* with the number of characters of
    the *length* [argument](/argument "wikilink"), starting from the
    *startposition* [argument](/argument "wikilink").
2.  substr(*string_dataitem*, *startposition*) results in a
    **substring** of *string_dataitem* with all characters from the
    *startposition* [argument](/argument "wikilink").

## applies to

-   [data item](/data_item "wikilink") *string_dataitem* with string
    [value type](/value_type "wikilink")
-   [literal](https://en.wikipedia.org/wiki/Literal_(computer_programming))
    or [parameter](/parameter "wikilink") *startposition* with uint32
    [value type](/value_type "wikilink")
-   [literal](https://en.wikipedia.org/wiki/Literal_(computer_programming))
    or [parameter](/parameter "wikilink") *length* with uint32 [value
    type](/value_type "wikilink")

## since version

1.  version with three [arguments](/argument "wikilink"): 5.15
2.  version with two [arguments](/argument "wikilink"): 7.142

## example

[`attribute`](/attribute "wikilink")<string>` substrA  (ADomain) := `**`substr`**`(A, 1, 3);`
[`attribute`](/attribute "wikilink")<string>` substr2A (ADomain) := `**`substr`**`(A, 1);`

|                    |           |                       |              |
|--------------------|-----------|-----------------------|--------------|
| A                  |           | **substrA**           | **substr2A** |
| 'Test'             | **'est**' | **'est**'             |              |
| '88hallo99'        | **'8ha**' | **'8hallo99**'        |              |
| '+)'               | **')**'   | **')**'               |              |
| 'twee woorden'     | **'wee**' | **'wee woorden**'     |              |
| ' test met spatie' | **'tes**' | **'test met spatie**' |              |

*ADomain, nr of rows = 5*

## see also

-   [left](/left "wikilink")
-   [right](/right "wikilink")