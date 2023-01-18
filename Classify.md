*[[Classify functions]] classify*

## syntax

- classify(*a*, *ClassBreak*)

## definition

classify(*a*, *ClassBreak*) results in a **classified data item** with the [[index numbers]] of the [[domain unit]] of [[data item]] ClassBreak. The resulting data item has the same domain unit as data item a.

## applies to

- *a*: numeric data item with Numeric [[value type]] to be classified.
- *ClassBreak*: [[data item]] with Numeric value type, used to classify the data. The ClassBreak data item contains the start value of each class. The end value of is derived from the ClassBreak value of the next class. The last class is always open.

## conditions

1. The [[values units|values unit]] of [[arguments|argument]] *a* and *ClassBreak* must match.

## example

<pre>
attribute&lt;m_5K&gt; classifyNrInh (DistrictDomain) := <B>classify(</B>NrInh, inh_4K/ClassBreaks<B>)</B>;
</pre>

<table>
<tbody>
<tr class="odd">
<td><p>NrInh<p><td>

<td><p><strong>ClassifyNrInh<strong><p><td>
<tr>
<tr class="even">
<td><p>550<p><td>
<td><p><strong>2<strong><p><td>

<tr>
<tr class="odd">
<td><p>1025<p><td>
<td><p><strong>3<strong><p><td>

<tr>
<tr class="even">
<td><p>300<p><td>
<td><p><strong>2<strong><p><td>

<tr>
<tr class="odd">
<td><p>200<p><td>
<td><p><strong>1<strong><p><td>

<tr>
<tr class="even">
<td><p>0<p><td>
<td><p><strong>0<strong><p><td>

<tr>
<tr class="odd">
<td><p>null<p><td>
<td><p><strong>null<strong><p><td>

<tr>
<tr class="even">
<td><p>300<p><td>
<td><p><strong>2<strong><p><td>

<tr>
<tr class="odd">
<td><p>2<p><td>
<td><p><strong>0<strong><p><td>

<tr>
<tr class="even">
<td><p>20<p><td>
<td><p><strong>0<strong><p><td>

<tr>
<tr class="odd">
<td><p>55<p><td>
<td><p><strong>0<br >
<strong><p><td>

<tr>
<tr class="even">
<td><p>860<p><td>
<td><p><strong>3<strong><p><td>

<tr>
<tr class="odd">
<td><p>1025<p><td>
<td><p><strong>3<strong><p><td>

<tr>
<tr class="even">
<td><p>1025<p><td>
<td><p><strong>3<strong><p><td>

<tr>
<tr class="odd">
<td><p>100<p><td>
<td><p><strong>1<strong><p><td>

<tr>
<tr class="even">
<td><p>750<p><td>
<td><p><strong>2<strong><p><td>

<tr>
<tbody>
<table>

*Table District, nr of rows = 15*;

| inh_4K/ClassBreaks |
|--------------------|
| 0                  |
| 100                |
| 300                |
| 800                |

*Table inh_4K, nr of rows = 4*