---
title: Replace value
permalink: /Replace_value/
---

*[String functions](/String_functions "wikilink") replace_value*

## syntax

-   replace_value(*source_string_dataitem*, *old_string*, *new_string*)

## definition

replace_value(*source_string_dataitem*, *old_string*, *new_string*)
**replace_values ''old_string***in the*source_string_dataitem'' **with
*new_string***.

## description

The replace_value function replaces only string values that fully
matches. The [replace](/replace "wikilink") function replaces full and
substrings in *source_string_dataitem*.

The replace_value function is [case
insensitive](https://en.wikipedia.org/wiki/Case_sensitivity)

## applies to

-   [data items](/data_item "wikilink") *source_string_dataitem*,
    *old_string*, *new_string* with string [value
    type](/value_type "wikilink")

## conditions

The domain unit of all [arguments](/argument "wikilink") must match or
be [void](/void "wikilink")
([literals](https://en.wikipedia.org/wiki/Literal_(computer_programming))
or [parameters](/parameter "wikilink") can be compared to [data
items](/data_item "wikilink") of any [domain](/domain_unit "wikilink"))

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<string>` replace_valueA (ADomain) := `**`replace_value`**`(A, 'Tes', 'Taart');`

|                 |                     |                    |
|-----------------|---------------------|--------------------|
| A               |                     | **replace_valueA** |
| 'Tes'           | **'Taart**'         |                    |
| 'tes'           | **'Taart**'         |                    |
| '88hallo99'     | **'88hallo99**'     |                    |
| 'Test met Text' | **'Test met Text**' |                    |
| 'Tes met Test'  | **'Tes met Test**'  |                    |

*ADomain, nr of rows = 5*'

## see also

-   [replace](/replace "wikilink")
-   [regex_replace](/regex_replace "wikilink")