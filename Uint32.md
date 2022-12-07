---
title: Uint32
permalink: /Uint32/
---

*[Conversion functions](/Conversion_functions "wikilink") uint32*

## concept

1.  uint32 is a 32 bits (4 bytes) unsigned integer [value
    type](/value_type "wikilink").
2.  uint32() is a function converting [data
    items](/data_item "wikilink") or [units](/unit "wikilink") of other
    [value types](/value_type "wikilink") to the uint32 [value
    type](/value_type "wikilink").

The next topics on this page describe the uint32() function.

## syntax

-   uint32(*a*)
-   *[literal](https://en.wikipedia.org/wiki/Literal_(computer_programming))*w

## description

The uint32() function may be used to denote a
[literal](https://en.wikipedia.org/wiki/Literal_(computer_programming))
to a uint32 [value type](/value_type "wikilink") but this is not
necessary, as
[literals](https://en.wikipedia.org/wiki/Literal_(computer_programming))
are by default considered as uint32.

## definition

uint32(*a*) results in a **32 bits(4 bytes) unsigned integer**
[item](/tree_item "wikilink") converted from
[item](/tree_item "wikilink") *a*. The function results for:

-   *integer* [data items](/data_item "wikilink"): the integer value is
    interpreted as uint32 value, if the value exceeds the allowed value
    range for the uint32 [value type](/value_type "wikilink"), the
    resulting value will be null;
-   *float32/64* [data items](/data_item "wikilink"): the value before
    the decimal point (so 1.9 will be rounded off to 1 and 2.0 to 2). If
    the value exceeds the allowed value range for the uint32 [value
    type](/value_type "wikilink"), the resulting value will be null;
-   *boolean* [data items](/data_item "wikilink"): 1 for True values and
    0 for False values;
-   *string* [data items](/data_item "wikilink"), if the value starts
    with an allowed numeric value for the [value
    type](/value_type "wikilink"), this value is converted to a uint32
    [value type](/value_type "wikilink"). Other characters after the
    numeric values are ignored. If the string does not start with an
    allowed numeric value for the [value type](/value_type "wikilink"),
    the resulting value will be null;
-   *[units](/unit "wikilink")*, a 32 bits(4 bytes) unsigned integer
    unit of the converted unit.

## applies to

-   [data item](/data_item "wikilink") or [unit](/unit "wikilink") with
    Numeric, uint2, uint4, bool or string [value
    type](/value_type "wikilink")

## since version

-   5.15
-   u suffix: since 7.105

## example

`1. `[`parameter`](/parameter "wikilink")<uint32>` uint32Numeric1 := `**`uint32`**`(1);`
`2. `[`parameter`](/parameter "wikilink")<uint32>` uint32Numeric1 := 1`**`w`**`;`

`3. `[`attribute`](/attribute "wikilink")<uint32>` uint32A (ADomain) := `**`uint32`**`(A);    `
`4. `[`attribute`](/attribute "wikilink")<uint32>` uint32B (ADomain) := `**`uint32`**`(B);`

|            |             |             |             |             |
|------------|-------------|-------------|-------------|-------------|
| A(float32) | B(string)   |             | **uint32A** | **uint32B** |
| 0          | 'Hello'     | **0**       | **null**    |             |
| 1          | 'Test'      | **1**       | **null**    |             |
| 1000000    | null        | **1000000** | **null**    |             |
| -2.5       | 'Two words' | **null**    | **null**    |             |
| 99.9       | '88a'       | **99**      | **88**      |             |

*ADomain, nr of rows = 5*