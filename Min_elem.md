---
title: Min elem
permalink: /Min_elem/
---

*[Ordering functions](/Ordering_functions "wikilink") minimum element*

## syntax

min_elem(*a*, *b*, .. , *n*)

## definition

min_elem(*a*, *b*, .. , *n*) results in a [data
item](/data_item "wikilink") with the **lowest value** of the
[arguments](/argument "wikilink") in the element-by-element comparison.

The [domain unit](/domain_unit "wikilink") of the resulting item is the
same as the [domain units](/domain_unit "wikilink") of all
[arguments](/argument "wikilink") of the function.

The [values unit](/values_unit "wikilink") of the resulting item is the
[values unit](/values_unit "wikilink") of the of all
[arguments](/argument "wikilink") of the function.

## applies to

[Data items](/data_item "wikilink") with Numeric or string [value
type](/value_type "wikilink")

## conditions

1.  [Domain](/domain_unit "wikilink") of the arguments must match or be
    void.
2.  [Arguments](/argument "wikilink") must have matching:
    -   [value type](/value_type "wikilink")
    -   [metric](/metric "wikilink")

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<uint32>` min_elemABC (ADomain) := `**`min_elem`**`(A, B, C);`

<table>
<tbody>
<tr class="odd">
<td><p>A(int32),<br />
sequencenr: 0</p></td>
<td><p>B(int32),<br />
sequencenr: 1</p></td>
<td><p>C(int32),<br />
sequencenr: 2</p></td>
<td></td>
<td><p><strong>min_elemABC</strong></p></td>
</tr>
<tr class="even">
<td><p>0</p></td>
<td><p>1</p></td>
<td><p>2</p></td>
<td><p><strong>0</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>1</p></td>
<td><p>-1</p></td>
<td><p>4</p></td>
<td><p><strong>-1</strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>-2</p></td>
<td><p>2</p></td>
<td><p>2</p></td>
<td><p><strong>-2</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>4</p></td>
<td><p>0</p></td>
<td><p>7</p></td>
<td><p><strong>0</strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>999</p></td>
<td><p>111</p></td>
<td><p>-5</p></td>
<td><p><strong>-5</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>null</p></td>
<td><p>0</p></td>
<td><p>0</p></td>
<td><p><strong>0</strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>0</p></td>
<td><p>null</p></td>
<td><p>0</p></td>
<td><p><strong>0</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>0</p></td>
<td><p>0</p></td>
<td><p>null</p></td>
<td><p><strong>0</strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>null</p></td>
<td><p>null</p></td>
<td><p>null</p></td>
<td><p><strong>null</strong></p></td>
<td></td>
</tr>
</tbody>
</table>

*MDomain, nr of rows = 10*

*In earlier versions (before 7.202) a null value in one of the arguments
could result in a null value of the resulting data item. This now only
occurs if all arguments have null values.*

## see also

-   [argmin](/argmin "wikilink")
-   [max_elem](/max_elem "wikilink")