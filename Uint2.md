*[[Conversion functions]] Uint2*

## concept

1.  uint2 is a 2 bits unsigned integer [[Sub Byte Element]].
2.  uint2() is a function converting [[data items|data item]] or [[units|unit]] of other [[value types|value type]] to the uint2 value type.

This page describes the uint2() function.

## syntax

- uint2(*a*)
- *[literal](https://en.wikipedia.org/wiki/Literal_(computer_programming))* u2

## definition

uint2(*a*) results in a **2 bits unsigned integer** [[item|tree item]] converted from  item *a*. The function results for:

- *integer* data items: the integer value is interpreted as uint2 value, if the value exceeds the allowed value range for the uint2 value type, the resulting value will be 0;
- *float32/64* data items: the value before the decimal point (so 1.9 will be rounded off to 1 and 2.0 to 2). If that value exceeds the allowed value range for the uint2 value type, the resulting value will be 0. **Since GeoDMS 20.24.0** the range is checked on the value before the decimal point, so 3.9 gives 3 and 4.0 gives 0; up to 20.23.1 it was checked on the float itself, and a value between 3 and 4 gave 0;
- *boolean* data items: 1 for True values and 0 for False values;
- *string* [[data items|data item]], if the value starts with an allowed numeric value for the [[value type]], this value is converted to a uint2 value type. Other characters after the numeric values are ignored. If the string does not start with an allowed numeric value for the value type, the resulting value will be 0; 
- *units*, a 2 bits unsigned integer unit of the converted unit.

## applies to

- data item or unit with Numeric, uint4, bool or string value type

## since version

- 5.15
- u2 suffix: since 7.105; since 20.24.0 a literal outside the range 0 to 3, such as `4u2`, is refused instead of becoming 0 (see [[Literal]])

## example

```
1. parameter<uint2> uint2Numeric1 := uint2(1);
2. parameter<uint2> uint2Numeric1 := 1u2;

3. attribute<uint2> uint2A (ADomain) := uint2(A);
4. attribute<uint2> uint2B (ADomain) := uint2(B);
```

| A(float32) | B(string)   | **uint2A** | **uint2B** |
|-----------:|-------------|-----------:|-----------:|
| 0          | 'Hello'     | **0**      | **0**      |
| 1          | 'Test'      | **1**      | **0**      |
| 1000000    | null        | **0**      | **0**      |
| -2.5       | 'Two words' | **0**      | **0**      |
| 99.9       | '88a'       | **0**      | **0**      |

*ADomain, nr of rows = 5*