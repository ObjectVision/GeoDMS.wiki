*[[Ordering functions]] minimum element*

## syntax

min_elem(*a*, *b*, .. , *n*)

## definition

min_elem(*a*, *b*, .. , *n*) results in a [[data item]] with the **lowest value** of the [[arguments|argument]] in the element-by-element comparison.

The [[domain unit]] of the resulting item is the same as the domain units of all arguments of the function.

The [[values unit]] of the resulting item is the values unit of the of all arguments of the function.

## applies to

Data items with Numeric or string value type

## conditions

1. Domain of the arguments must match or be void.
2. Arguments must have matching:
    - [[value type]]
    - [[metric]]

## example

<pre>
attribute&lt;uint32&gt; min_elemABC (MDomain) := <B>min_elem(</B>A, B, C<B>)</B>;
</pre>


|A(int32),<BR>sequencenr: 0|B(int32),<BR>sequencenr: 1|C(int32),<BR>sequencenr: 2|min_elemABC|
|-------------------------:|-------------------------:|-------------------------:|----------:|
|0                         |1                         |2                         |**0**      |
|1                         |-1                        |4                         |**-1**     |
|-2                        |2                         |2                         |**-2**     |
|4                         |0                         |7                         |**0**      |
|999                       |111                       |-5                        |**-5**     |
|2                         |null                      |1                         |**0**      |
|0                         |1                         |null                      |**0**      |
|null                      |1                         |2                         |**0**      |
|null                      |null                      |null                      |**null**   |
*MDomain, nr of rows = 9*

<table>
<tbody>
<tr class="odd">
<td><p>A(int32),<br />
sequencenr: 0</p></td>
<td><p>B(int32),<br />
sequencenr: 1</p></td>
<td><p>C(int32),<br />
sequencenr: 2</p></td>

<td><p><strong>min_elemABC</strong></p></td>
</tr>
<tr class="even">
<td><p>0</p></td>
<td><p>1</p></td>
<td><p>2</p></td>
<td><p><strong>0</strong></p></td>

</tr>
<tr class="odd">
<td><p>1</p></td>
<td><p>-1</p></td>
<td><p>4</p></td>
<td><p><strong>-1</strong></p></td>

</tr>
<tr class="even">
<td><p>-2</p></td>
<td><p>2</p></td>
<td><p>2</p></td>
<td><p><strong>-2</strong></p></td>

</tr>
<tr class="odd">
<td><p>4</p></td>
<td><p>0</p></td>
<td><p>7</p></td>
<td><p><strong>0</strong></p></td>

</tr>
<tr class="even">
<td><p>999</p></td>
<td><p>111</p></td>
<td><p>-5</p></td>
<td><p><strong>-5</strong></p></td>

</tr>
<tr class="odd">
<td><p>null</p></td>
<td><p>0</p></td>
<td><p>0</p></td>
<td><p><strong>0</strong></p></td>

</tr>
<tr class="even">
<td><p>0</p></td>
<td><p>null</p></td>
<td><p>0</p></td>
<td><p><strong>0</strong></p></td>

</tr>
<tr class="odd">
<td><p>0</p></td>
<td><p>0</p></td>
<td><p>null</p></td>
<td><p><strong>0</strong></p></td>

</tr>
<tr class="even">
<td><p>null</p></td>
<td><p>null</p></td>
<td><p>null</p></td>
<td><p><strong>null</strong></p></td>

</tr>
</tbody>
</table>

*MDomain, nr of rows = 10*

*In earlier versions (before 7.202) a null value in one of the arguments could result in a null value of the resulting data item. This now only occurs if all arguments have null values.*

## see also

- [[argmin]]
- [[max_elem]]