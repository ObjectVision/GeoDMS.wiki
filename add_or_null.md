*[[Arithmetic functions]] add_or_null*

## syntax

-   add_or_null(*a, b*)

## definition

add_or_null(*a, b*) results in the element-by-element [**addition**](http://en.wikipedia.org/wiki/Addition) of corresponding values of the [[data items|data item]]: *a*, *b*, ... ... If the result of the addition exceeds the maximum value of the [[value type]], the add_or_null function results in the value [[null]]   

## applies to

Data items with Numeric, Point, or String [[value type]].

## conditions

1.  [[Domain units|domain unit]] of the [[arguments|argument]] must match or be [[void]], ([literals](http://en.wikipedia.org/wiki/Literal_(computer_programming)) or [[parameters|parameter]] can be added to data items of any domain).
2.  Arguments must have matching:
    -   value type
    -   metric

## example

<pre>
1. attribute&lt;float32&gt; addABC (ADomain) := <B>add(</B>A, B, C<B>)</B>;
</pre>

| A   | B    | C   | **addABC**|
|----:|-----:|----:|----------:|
| 0   | 1    | 0   | **1**     |
| 1   | -1   | 1   | **1**     |
| -2  | 2    | 4   | **4**     |
| 3.6 | 1.44 | 7   | **12.04** |
| 999 | 111  | -5  | **1105**  |

*ADomain, nr of rows = 5*

## see also

-   [[add]]