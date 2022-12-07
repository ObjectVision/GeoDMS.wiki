---
title: Uint16
permalink: /Uint16/
---

*[Conversion functions](/Conversion_functions "wikilink") uint16*

## concept

1.  uint16 is a 16 bits (2 bytes) unsigned integer [value
    type](/value_type "wikilink").
2.  uint16() is a function converting [data
    items](/data_item "wikilink") or [units](/unit "wikilink") of other
    [value types](/value_type "wikilink") to the uint16 [value
    type](/value_type "wikilink").

The next topics on this page describe the uint16() function.

## syntax

-   uint16(*a*)
-   *[literal](https://en.wikipedia.org/wiki/Literal_(computer_programming))*w

## definition

uint16(*a*) results in a **16 bits(2 bytes) unsigned integer**
[item](/tree_item "wikilink") converted from
[item](/tree_item "wikilink") *a*. The function results for:

-   *integer* [data items](/data_item "wikilink"): the integer value is
    interpreted as uint16 value, if the value exceeds the allowed value
    range for the uint16 [value type](/value_type "wikilink"), the
    resulting value will be null;
-   *float32/64* [data items](/data_item "wikilink"): the value before
    the decimal point (so 1.9 will be rounded off to 1 and 2.0 to 2). If
    the value exceeds the allowed value range for the uint16 [value
    type](/value_type "wikilink"), the resulting value will be null;
-   *boolean* [data items](/data_item "wikilink"): 1 for True values and
    0 for False values;
-   *string* [data items](/data_item "wikilink"), if the value starts
    with an allowed numeric value for the [value
    type](/value_type "wikilink"), this value is converted to a uint16
    [value type](/value_type "wikilink"). Other characters after the
    numeric values are ignored. If the string does not start with an
    allowed numeric value for the [value type](/value_type "wikilink"),
    the resulting value will be null;
-   *[units](/unit "wikilink")*, a 16 bits(2 bytes) unsigned integer
    unit of the converted unit.

## applies to

-   [data item](/data_item "wikilink") or [unit](/unit "wikilink") with
    Numeric, uint2, uint4, bool or string [value
    type](/value_type "wikilink")

## since version

-   5.15
-   w suffix: since 7.105

## example

`1. `[`parameter`](/parameter "wikilink")<uint16>` uint16Numeric1 := `**`uint16`**`(1);`
`2. `[`parameter`](/parameter "wikilink")<uint16>` uint16Numeric1 := 1`**`w`**`;`

`3. `[`attribute`](/attribute "wikilink")<uint16>` uint16A (ADomain) := `**`uint16`**`(A);    `
`4. `[`attribute`](/attribute "wikilink")<uint16>` uint16B (ADomain) := `**`uint16`**`(B);`

|            |             |          |             |             |
|------------|-------------|----------|-------------|-------------|
| A(float32) | B(string)   |          | **uint16A** | **uint16B** |
| 0          | 'Hello'     | **0**    | **null**    |             |
| 1          | 'Test'      | **1**    | **null**    |             |
| 1000000    | null        | **null** | **null**    |             |
| -2.5       | 'Two words' | **null** | **null**    |             |
| 99.9       | '88a'       | **99**   | **88**      |             |

*ADomain, nr of rows = 5*