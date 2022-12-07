---
title: Bool
permalink: /Bool/
---

*[Conversion functions](/Conversion_functions "wikilink") bool*

## concept

1.  bool is a 1 bits [sub byte](/Sub_Byte_Element "wikilink") [value
    type](/value_type "wikilink"), with as possible values: True and
    False.
2.  bool () is a function converting [data items](/data_item "wikilink")
    or [units](/unit "wikilink") of other [value
    types](/value_type "wikilink") to the bool [value
    type](/value_type "wikilink").

The next topics on this page describe the bool() function.

## syntax

-   bool(*a*)

## definition

bool(*a*) results in a **boolean (True or False)**
[item](/tree_item "wikilink") converted from
[item](/tree_item "wikilink") *a*. The function results for:

-   numeric data items in True for non zero values and False for zero
    values of [data item](/data_item "wikilink") a;
-   string [data items](/data_item "wikilink") in True for all values
    starting with the character "T" and False for other values of [data
    item](/data_item "wikilink") a.
-   [units](/unit "wikilink"), a boolean (1 bit) unit of the converted
    unit.

## applies to

-   [data item](/data_item "wikilink") or [unit](/unit "wikilink") with
    Numeric, uint2, uint4 or string [value type](/value_type "wikilink")

## since version

5.15

## example

`1. `[`attribute`](/attribute "wikilink")<bool>` boolA (ADomain) := bool(A);    `
`2. `[`attribute`](/attribute "wikilink")<bool>` boolB (ADomain) := bool(B);`

|            |             |           |           |           |
|------------|-------------|-----------|-----------|-----------|
| A(float32) | B(string)   |           | **boolA** | **boolB** |
| 0          | 'Hello'     | **False** | **False** |           |
| 1          | 'Test'      | **True**  | **True**  |           |
| 1000000    | null        | **True**  | **False** |           |
| -2.5       | 'Two words' | **True**  | **True**  |           |
| 99.9       | '88a'       | **True**  | **False** |           |

*ADomain, nr of rows = 5*