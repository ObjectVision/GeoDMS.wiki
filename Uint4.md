---
title: Uint4
permalink: /Uint4/
---

*[Conversion functions](/Conversion_functions "wikilink") uint4*

## concept

1.  uint4 is a 2 bits unsigned integer [sub
    byte](/Sub_Byte_Element "wikilink") [value
    type](/value_type "wikilink").
2.  uint4() is a function converting [data items](/data_item "wikilink")
    or [units](/unit "wikilink") of other [value
    types](/value_type "wikilink") to the uint4 [value
    type](/value_type "wikilink").

The next topics on this page describe the uint4() function.

## syntax

-   uint4(*a*)
-   *[literal](https://en.wikipedia.org/wiki/Literal_(computer_programming))*u4

## definition

uint4(*a*) results in a **2 bits unsigned integer**
[item](/tree_item "wikilink") converted from
[item](/tree_item "wikilink") *a*. The function results for:

-   *integer* [data items](/data_item "wikilink"): the integer value is
    interpreted as uint4 value, if the value exceeds the allowed value
    range for the uint4 [value type](/value_type "wikilink"), the
    resulting value will be 0;
-   *float32/64* [data items](/data_item "wikilink"): the value before
    the decimal point (so 1.9 will be rounded off to 1 and 2.0 to 2). If
    the value exceeds the allowed value range for the uint4 [value
    type](/value_type "wikilink"), the resulting value will be 0;
-   *boolean* [data items](/data_item "wikilink"): 1 for True values and
    0 for False values;
-   *string* [data items](/data_item "wikilink"), if the value starts
    with an allowed numeric value for the [value
    type](/value_type "wikilink"), this value is converted to a uint4
    [value type](/value_type "wikilink"). Other characters after the
    numeric values are ignored. If the string does not start with an
    allowed numeric value for the [value type](/value_type "wikilink"),
    the resulting value will be 0;
-   *[units](/unit "wikilink")*, a 4 bits unsigned integer unit of the
    converted unit.

## applies to

-   [data item](/data_item "wikilink") or [unit](/unit "wikilink") with
    Numeric, uint2, bool or string [value type](/value_type "wikilink")

## since version

-   5.15
-   u2 suffix: since 7.105

## example

`1. `[`parameter`](/parameter "wikilink")<uint4>` uint4Numeric1 := `**`uint4`**`(1);`
`2. `[`parameter`](/parameter "wikilink")<uint4>` uint4Numeric1 := 1`**`u4`**`;`

`3. `[`attribute`](/attribute "wikilink")<uint4>` uint4A (ADomain) := `**`uint4`**`(A);    `
`4. `[`attribute`](/attribute "wikilink")<uint4>` uint4B (ADomain) := `**`uint4`**`(B);`

|            |             |       |            |            |
|------------|-------------|-------|------------|------------|
| A(float32) | B(string)   |       | **uint4A** | **uint4B** |
| 0          | 'Hello'     | **0** | **0**      |            |
| 1          | 'Test'      | **1** | **0**      |            |
| 1000000    | null        | **0** | **0**      |            |
| -2.5       | 'Two words' | **0** | **0**      |            |
| 99.9       | '88a'       | **0** | **0**      |            |

*ADomain, nr of rows = 5*