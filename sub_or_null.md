*[[Arithmetic functions]] sub_or_null*

## syntax

- sub_or_null(*a, b*)


<details><summary>dummy dropdown:</summary>
<ul>
  <li>Coffee $test$ </li>
  <li>Tea</li>
  <li>Milk</li>
</ul>
</details>

## definition

sub_or_null(*a, b*) results in the element-by-element [**subtraction**](http://en.wikipedia.org/wiki/Subtraction) of corresponding values of the [[data items|data item]]: *a* and *b*. If the result of the addition exceeds the MinValue or MaxValue of the [[value type]], the sub_or_null function results in the value [[null]].

## applies to

Data items with Numeric, Point, or String [[value type]].

## conditions

1.  [[Domain units|domain unit]] of the [[arguments|argument]] must match or be [[void]], ([literals](http://en.wikipedia.org/wiki/Literal_(computer_programming)) or [[parameters|parameter]] can be added to data items of any domain).
2.  Arguments must have matching:
    -   value type
    -   metric

## example

<pre>
1. attribute&lt;uint8&gt; sub_or_null_AB (ADomain) := <B>sub_or_null(</B>A, B<B>)</B>;
</pre>

| A   | B     | **sub_or_null_AB**|
|----:|------:|------------------:|
|   0 |    1  | **null**          |
|   1 | null  | **null**          |
| 200 |   54  | **146**           |
|  50 |  100  | **null**          |
| 222 |  111  | **111**           |

*ADomain, nr of rows = 5*

## see also

-   [[sub]]

## work-around with backward compatibility for numeric overflow issues after GeoDMS 14.1.0 

Old situation giving numeric overflow issues:
```
attribute<string> prev_name  := MakeDefined(name[id(.) -1b], 'StartingYear');
```

With the new sub_or_null() operator:
```
attribute<string> prev_name  := MakeDefined(name[sub_or_null(id(.),1b)], 'StartingYear');
```

Preferred backwards compatible option:
```
attribute<string> prev_name  := id(.) >= 1b ? name[id(.) - min_elem( id(.), 1b)] : 'StartingYear';
```

Alternative, which looks more like the old one:
```
attribute<string> prev_name  := MakeDefined(name[id(.) >= 1b ? id(.) - min_elem(id(.), 1b) : 0b/0b], 'StartingYear');
```

