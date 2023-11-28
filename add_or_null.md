*[[Arithmetic functions]] add_or_null*

## syntax

-   add_or_null(*a, b*)

## definition

add_or_null(*a, b*) results in the element-by-element [**addition**](http://en.wikipedia.org/wiki/Addition) of corresponding values of the [[data items|data item]]: *a* and *b*. If the result of the addition exceeds the MinValue or MaxValue of the [[value type]], the add_or_null function results in the value [[null]].

## applies to

Data items with Numeric, Point, or String [[value type]].

## conditions

1.  [[Domain units|domain unit]] of the [[arguments|argument]] must match or be [[void]], ([literals](http://en.wikipedia.org/wiki/Literal_(computer_programming)) or [[parameters|parameter]] can be added to data items of any domain).
2.  Arguments must have matching:
    -   value type
    -   metric

## example

<pre>
1. attribute&lt;uint8&gt; add_or_null_AB (ADomain) := <B>add_or_null_AB(</B>A, B<B>)</B>;
</pre>

| A   | B     | **add_or_null_AB**|
|----:|------:|------------------:|
|   0 |    1  |    **1**          |
|   1 | null  | **null**          |
| 200 |   54  | **254**           |
|  50 |  100  | **150**           |
| 222 |  111  | **null**          |

*ADomain, nr of rows = 5*

## see also

-   [[add]]