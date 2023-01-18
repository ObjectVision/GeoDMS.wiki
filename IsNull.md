*[[Predicates functions]] IsNull*

## syntax

-   IsNull(*a*)

## definition

IsNull(*a*) results in a boolean [[data item]] with values **True for [[null]] and False for non null values** of data item *a*.

## applies to

- data item with Numeric, Point or string [[value type]]

## example
<pre>
attribute<bool> IsNull (ADomain) := <B>IsNull(</B>A<B>)</B>;
</pre>

<table class="wikitable" border="1">
<tr class="c434">
<td valign="top">

A(float32)

</td>
<td class="c433" rowspan="6" valign="top">

 

</td>
<td valign="top">

<strong>IsNullA</strong>

</td>
</tr>
<tr class="c437">
<td style="text-align: right;" valign="top">

0

</td>
<td valign="top">

<strong>False</strong>

</td>
</tr>
<tr class="c438">
<td style="text-align: right;" valign="top">

null

</td>
<td valign="top">

<strong>True</strong>

</td>
</tr>
<tr class="c439">
<td style="text-align: right;" valign="top">

1000000

</td>
<td valign="top">

<strong>False</strong>

</td>
</tr>
<tr class="c440">
<td style="text-align: right;" valign="top">

-2.5

</td>
<td valign="top">

<strong>False</strong>

</td>
</tr>
<tr>
<td style="text-align: right;" valign="top">

99.9

</td>
<td valign="top">

<strong>False</strong>

</td>
</tr>
</table>

<em>ADomain, nr of rows = 5</em>

## see also

-   [IsDefined](IsDefined "wikilink")