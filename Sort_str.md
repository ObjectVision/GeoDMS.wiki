---
title: Sort str
permalink: /Sort_str/
---

*[String functions](/String_functions "wikilink") sort_str(ing)*

## syntax

-   sort_str(*string_dataitem*)

## definition

sort_str(*string_dataitem*) **sorts** [data item](/data_item "wikilink")
*string_dataitem* in **ascending order** (ASCII sort sequence).

## description

The sort_str function is [case
sensitive](https://en.wikipedia.org/wiki/Case_sensitivity).

Use the [reverse](/reverse "wikilink") function on a sorted string to
sort in descending order (see example).

## applies to

-   [data items](/data_item "wikilink") *string_dataitem* with string
    [value type](/value_type "wikilink")

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<string>` sortA_asc  (ADomain) := `**`sort_str`**`(A); `
[`attribute`](/attribute "wikilink")<string>` sortA_desc (ADomain) := reverse(sortA_asc);`

|                    |                        |                    |           |
|--------------------|------------------------|--------------------|-----------|
| A                  |                        | **sortA_asc**      | srtA_desc |
| 'Test'             | **' test met spatie**' | 'twee woorden'     |           |
| '88hallo99'        | **'+)**'               | 'Test'             |           |
| '+)'               | **'88hallo99**'        | '88hallo99'        |           |
| 'twee woorden'     | **'Test**'             | '+)'               |           |
| ' test met spatie' | **'twee woorden**'     | ' test met spatie' |           |

*ADomain, nr of rows = 5*

## see also

-   [sort](/sort "wikilink")
-   [reverse](/reverse "wikilink")