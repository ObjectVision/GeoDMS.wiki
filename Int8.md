---
title: Int8
permalink: /Int8/
---

*[Conversion functions](/Conversion_functions "wikilink") int8*

## concept

1.  int8 is a 8 bits (1 byte) signed integer [value
    type](/value_type "wikilink").
2.  int8() is a function converting [data items](/data_item "wikilink")
    or [units](/unit "wikilink") of other [value
    types](/value_type "wikilink") to the int8 [value
    type](/value_type "wikilink").

The next topics on this page describe the int8() function.

## syntax

-   int8(*a*)
-   *[literal](https://en.wikipedia.org/wiki/Literal_(computer_programming))*c

## definition

int8(*a*) results in a **8 bits(1 byte) signed integer**
[item](/tree_item "wikilink") converted from
[item](/tree_item "wikilink") *a*. The function results for:

-   *integer* [data items](/data_item "wikilink"): the integer value is
    interpreted as int8 value, if the value exceeds the allowed value
    range for the int8 [value type](/value_type "wikilink"), the
    resulting value will be null;
-   *float32/64* [data items](/data_item "wikilink"): the value before
    the decimal point (so 1.9 will be rounded off to 1 and 2.0 to 2). If
    the value exceeds the allowed value range for the int8 [value
    type](/value_type "wikilink"), the resulting value will be null;
-   *boolean* [data items](/data_item "wikilink"): 1 for True values and
    0 for False values;
-   *string* [data items](/data_item "wikilink"), if the value starts
    with an allowed numeric value for the [value
    type](/value_type "wikilink"), this value is converted to a int8
    [value type](/value_type "wikilink"). Other characters after the
    numeric values are ignored. If the string does not start with an
    allowed numeric value for the [value type](/value_type "wikilink"),
    the resulting value will be null;
-   *[units](/unit "wikilink")*, a 8 bits(1 byte) signed integer unit of
    the converted unit.

## applies to

-   [data item](/data_item "wikilink") or [unit](/unit "wikilink") with
    Numeric, uint2, uint4, bool or string [value
    type](/value_type "wikilink")

## since version

-   5.15
-   c suffix: since 7.105

## example

`1. `[`parameter`](/parameter "wikilink")<int8>` int8Numeric1 := `**`int8`**`(1);`
`2. `[`parameter`](/parameter "wikilink")<int8>` int8Numeric1 := 1`**`b`**`;`

`3. `[`attribute`](/attribute "wikilink")<int8>` int8A (ADomain) := `**`int8`**`(A);    `
`4. `[`attribute`](/attribute "wikilink")<int8>` int8B (ADomain) := `**`int8`**`(B);`

|            |             |          |           |           |
|------------|-------------|----------|-----------|-----------|
| A(float32) | B(string)   |          | **int8A** | **int8B** |
| 0          | 'Hello'     | **0**    | **null**  |           |
| 1          | 'Test'      | **1**    | **null**  |           |
| 1000000    | null        | **null** | **null**  |           |
| -2.5       | 'Two words' | **-2**   | **null**  |           |
| 99.9       | '88a'       | **99**   | **88**    |           |

*ADomain, nr of rows = 5*