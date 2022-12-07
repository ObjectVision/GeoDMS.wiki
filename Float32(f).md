---
title: Float32(f)
permalink: /Float32(f)/
---

*[Conversion functions](/Conversion_functions "wikilink") float32*

## concept

1.  float32 a 32 bits (4 bytes) floating point [value
    type](/value_type "wikilink").
2.  float32() is a function converting [data
    items](/data_item "wikilink") or [units](/unit "wikilink") of other
    [value types](/value_type "wikilink") to the float32 [value
    type](/value_type "wikilink").

The next topics on this page describe the float32() function.

## syntax

-   float32(a)
-   *[literal](https://en.wikipedia.org/wiki/Literal_(computer_programming))*f

## definition

float32(a) results in a **32 bits(4 bytes) floating point**
[item](/tree_item "wikilink") converted from
[item](/tree_item "wikilink") a. The function results for:

-   integer [data items](/data_item "wikilink"), the integer value is
    interpreted as floating point value (e.g. an integer value 1 is
    interpreted as 1.0), if the value exceeds the maximum value for the
    float32 [value type](/value_type "wikilink"), the result is
    [null](/null "wikilink");
-   float64 [data items](/data_item "wikilink"), we refer to
    documentation on calculation with floating point in your processor
    for more exact information on how values will be rounded off;
-   boolean [data items](/data_item "wikilink"), 1.0 for True values and
    0.0 for False values;
-   string [data items](/data_item "wikilink") if the value starts with
    an allowed numeric value for the [value
    type](/value_type "wikilink"), this value is converted to a float32
    [value type](/value_type "wikilink"). Other characters after the
    numeric values are ignored. If the string does not start with an
    allowed numeric value for the [value type](/value_type "wikilink"),
    the resulting value will be [null](/null "wikilink");
-   units, a 32 bits(4 bytes) floating point [unit](/unit "wikilink") of
    the converted [unit](/unit "wikilink").

## applies to

[Data items](/data_item "wikilink") or [unit](/unit "wikilink") with
Numeric, uint2, uint4, bool or string [value
type](/value_type "wikilink")

## since version

-   5.15,
-   f suffix since 7.105

## example

`1. `[`parameter`](/parameter "wikilink")<float32>` float32Numeric1 := `**`float32`**`(1);`
`2. `[`parameter`](/parameter "wikilink")<float32>` float32Numeric1 := 1`**`f`**`;`

`3. `[`attribute`](/attribute "wikilink")<float32>` float32A (ADomain) := `**`float32`**`(A);    `
`4. `[`attribute`](/attribute "wikilink")<float32>` float32B (ADomain) := `**`float32`**`(B);`

|            |             |             |              |              |
|------------|-------------|-------------|--------------|--------------|
| A(float32) | B(string)   |             | **float32A** | **float32B** |
| 0          | 'Hello'     | **0**       | **null**     |              |
| 1          | 'Test'      | **1**       | **null**     |              |
| 1000000    | null        | **1000000** | **null**     |              |
| -2.5       | 'Two words' | **-2**      | **null**     |              |
| 99.9       | '88a'       | **99**      | **88**       |              |

*ADomain, nr of rows = 5*