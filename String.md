---
title: String
permalink: /String/
---

*[Conversion functions](/Conversion_functions "wikilink") String*

## concept

-   string is a string [value type](/value_type "wikilink").
-   string() is a function converting [data
    items](/data_item "wikilink") or [units](/unit "wikilink") of other
    [value types](/value_type "wikilink") to the string [value
    type](/value_type "wikilink").

The next topics on this page describe the string() function.

## syntax

-   string(*a*)

## definition

-   string(*a*) results in a **string** [data
    item](/data_item "wikilink") converted from
    [item](/tree_item "wikilink") *a*.

## applies to

-   [data item](/data_item "wikilink") or [unit](/unit "wikilink") with
    Numeric, uint2, uint4, or bool [value type](/value_type "wikilink")

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<string>` `**`stringA`**` (ADomain) := `**`string`**`(A);`

|          |             |             |
|----------|-------------|-------------|
| A(int32) |             | **stringA** |
| 0        | **'0**'     |             |
| 1        | **'1**'     |             |
| 256      | **'256**'   |             |
| -100     | **'-100**'  |             |
| 9999     | **'-9999**' |             |

*ADomain, nr of rows = 5*