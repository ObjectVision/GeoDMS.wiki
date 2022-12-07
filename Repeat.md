---
title: Repeat
permalink: /Repeat/
---

*[String functions](/String_functions "wikilink") repeat*

## syntax

-   repeat(*string_dataitem*, *number*)

## definition

repeat(*string_dataitem*, *number*) **repeats** *number* (of) times the
values of *string_dataitem*.

## applies to

-   [data item](/data_item "wikilink") *string_dataitem* with string
    [value type](/value_type "wikilink")
-   [data item](/data_item "wikilink") *number* with uint32 [value
    type](/value_type "wikilink")

## conditions

The [domain unit](/domain_unit "wikilink") of [data
items](/data_item "wikilink") *string_dataitem* and *number* must match
([literals](https://en.wikipedia.org/wiki/Literal_(computer_programming))
or [parameters](/parameter "wikilink") can be compared to [data
items](/data_item "wikilink") of any [domain](/domain_unit "wikilink")).

## since version

5.35

## example

[`attribute`](/attribute "wikilink")<string>` repeatA (ADomain) := `**`repeat`**`(A, nr);`

|     |     |            |             |
|-----|-----|------------|-------------|
| A   | nr  |            | **repeatA** |
| '0' | 0   |            |             |
| '1' | 1   | **'1**'    |             |
| '2' | 2   | **'22**'   |             |
| '3' | 3   | **'333**'  |             |
| '4' | 4   | **'4444**' |             |

*ADomain, nr of rows = 5*