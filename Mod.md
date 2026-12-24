*[[Arithmetic functions]] modulo (%)*

## syntax

-   mod(*a*, *b*)
-   *a* % *b*

## definition

mod(*a*, *b*) or *a* % *b* is defined as *a* [**modulo**](https://en.wikipedia.org/wiki/Modulo_operation) *b*. The function results in the element-by-element remainder of division of the values of [[data item]] *a* by the corresponding values of data item *b*.

The result has the sign of *a*. For floating point values the quotient *a* / *b* is rounded to the value type before its fraction is dropped, so that `1.0 % 0.1` is 0, although a float64 holds a value for 0.1 that is slightly larger. A quotient of 2^53 or more (float64), or 2^24 or more (float32), says nothing about the remainder; the remainder of *a* and *b* as they are held is then calculated exactly.

## applies to

Data items with Numeric [[value type]]

## conditions

1.  Domain unit of the [[arguments|argument]] must match or be [[void]] ([literals](https://en.wikipedia.org/wiki/Literal_(computer_programming)) or [[parameters|parameter]] can be calculated with data items of any domain).
2.  Arguments must have matching:
    -   [[value type]]

## example

```
1. attribute<float32> AmodB (ADomain) := mod(A, B);
2. attribute<float32> AmodB (ADomain) := A % B;
```

| A   | B   |**AmodB**|
|----:|----:|--------:|
| 0   | 1   | **0**   |
| 1   | 1   | **0**   |
| 4   | 2   | **0**   |
| 7   | 3   | **1**   |
| -5  | -2  | **-1**  |

*ADomain, nr of rows = 5*