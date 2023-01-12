*[[Arithmetic functions]] modulo (%)*

## syntax

-   mod(*a*, *b*)
-   *a* % *b*

## definition

mod(*a*, *b*) or *a* % *b* is defined as *a* [**modulo**](https://en.wikipedia.org/wiki/Modulo_operation) *b*. The function results in the element-by-element remainder of division of the values of [[data item]] *a* by the corresponding values of [[data item]] *b*.

## applies to

[[Data items|data item]] with Numeric [[value type]]

## conditions

1.  [Domain](domain_unit "wikilink") of the [[arguments|argument]] must match or be [[void]] ([literals](https://en.wikipedia.org/wiki/Literal_(computer_programming)) or [[parameters|parameter]] can be calculated with [[data items|data item]] of any [[domain|domain unit]]).
2.  [[Arguments|argument]] must have matching:
    -   [[value type]]

## example

<pre>
attribute&lt;float32&gt; AmodB (ADomain) := <B>mod(</B>A, B<B>)</B>;
attribute&lt;float32&gt; AmodB (ADomain) := A <B>%</B> B;
</pre>

| A   | B   |**AmodB**|
|-----|-----|-------- |
| 0   | 1   | **0**   |
| 1   | 1   | **0**   |
| 4   | 2   | **0**   |
| 7   | 3   | **1**   |
| -5  | -2  | **-1**  |

*ADomain, nr of rows = 5*