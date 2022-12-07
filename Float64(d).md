---
title: Float64(d)
permalink: /Float64(d)/
---

*[Conversion functions](/Conversion_functions "wikilink") float64*

## concept

1.  float64 a 64 bits (8 bytes) floating point [value
    type](/value_type "wikilink").
2.  float64() is a function converting [data
    items](/data_item "wikilink") or [units](/unit "wikilink") of other
    [value types](/value_type "wikilink") to the float64 [value
    type](/value_type "wikilink").

The next topics on this page describe the float64() function.

## syntax

-   float64(a)
-   *[literal](https://en.wikipedia.org/wiki/Literal_(computer_programming))*d

## definition

float64(a) results in a **64 bits(8 bytes) floating point**
[item](/tree_item "wikilink") converted from
[item](/tree_item "wikilink") a. The function results for:

-   integer [data items](/data_item "wikilink"), the integer value is
    interpreted as floating point value (e.g. an integer value 1 is
    interpreted as 1.0), if the value exceeds the maximum value for the
    float64 [value type](/value_type "wikilink"), the result is
    [null](/null "wikilink");
-   float32 [data items](/data_item "wikilink"), we refer to
    documentation on calculation with floating point in your processor
    for more exact information on how values will be rounded off;
-   boolean [data items](/data_item "wikilink"), 1.0 for True values and
    0.0 for False values;
-   string [data items](/data_item "wikilink") if the value starts with
    an allowed numeric value for the [value
    type](/value_type "wikilink"), this value is converted to a float64
    [value type](/value_type "wikilink"). Other characters after the
    numeric values are ignored. If the string does not start with an
    allowed numeric value for the [value type](/value_type "wikilink"),
    the resulting value will be [null](/null "wikilink");
-   units, a 64 bits(8 bytes) floating point [unit](/unit "wikilink") of
    the converted [unit](/unit "wikilink").

## description

The float64() function may be used to denote a
[literal](https://en.wikipedia.org/wiki/Literal_(computer_programming))
to a float64 [value type](/value_type "wikilink") but this is not
necessary, as
[literals](https://en.wikipedia.org/wiki/Literal_(computer_programming)).0
(e.g. 1.0) are by default considered as float64.

## applies to

[Data items](/data_item "wikilink") or [unit](/unit "wikilink") with
Numeric, uint2, uint4, bool or string [value
type](/value_type "wikilink")

## since version

-   5.15,
-   d suffix since 7.105

## example

`1. `[`parameter`](/parameter "wikilink")<float64>` float64Numeric1 := `**`float64`**`(1);`
`2. `[`parameter`](/parameter "wikilink")<float64>` float64Numeric1 := 1`**`d`**`;`

`3. `[`attribute`](/attribute "wikilink")<float64>` float64A (ADomain) := `**`float64`**`(A);    `
`4. `[`attribute`](/attribute "wikilink")<float64>` float64B (ADomain) := `**`float64`**`(B);`

|            |             |             |              |              |
|------------|-------------|-------------|--------------|--------------|
| A(float64) | B(string)   |             | **float64A** | **float64B** |
| 0          | 'Hello'     | **0**       | **null**     |              |
| 1          | 'Test'      | **1**       | **null**     |              |
| 1000000    | null        | **1000000** | **null**     |              |
| -2.5       | 'Two words' | **-2**      | **null**     |              |
| 99.9       | '88a'       | **99**      | **88**       |              |

*ADomain, nr of rows = 5*