---
title: Argmin
permalink: /Argmin/
---

*[Ordering functions](/Ordering_functions "wikilink") argmin*

## syntax

argmin(*a*, *b*, .. , *n*)

## definition

argmin(*a*, *b*, .. , *n*) results in a uint32 [data
item](/data_item "wikilink") with the order number of the
[argument](/argument "wikilink") with the **lowest value** for the
element-by-element comparison.

The [domain unit](/domain_unit "wikilink") of the resulting item is the
same as the [domain units](/domain_unit "wikilink") of all
[arguments](/argument "wikilink") of the function.

The [values unit](/values_unit "wikilink") of the resulting item is
[value type](/value_type "wikilink") of the [domain
unit](/domain_unit "wikilink") of of all
[arguments](/argument "wikilink") of the function.

If the lowest value occurs more than once, the function results the
first order number.

'null' is considered higher than any other value.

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

[`attribute`](/attribute "wikilink")<uint32>` argminABC (DomDomain) := `**`argmin`**`(A, B, C);`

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
<td><p><strong>argminABC</strong></p></td>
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
<td><p><strong>1</strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>-2</p></td>
<td><p>2</p></td>
<td><p>2</p></td>
<td><p><strong>0</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>4</p></td>
<td><p>0</p></td>
<td><p>7</p></td>
<td><p><strong>1</strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>999</p></td>
<td><p>111</p></td>
<td><p>-5</p></td>
<td><p><strong>2</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>2</p></td>
<td><p>null</p></td>
<td><p>1</p></td>
<td><p><strong>2</strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>0</p></td>
<td><p>1</p></td>
<td><p>null</p></td>
<td><p><strong>0</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>null</p></td>
<td><p>1</p></td>
<td><p>2</p></td>
<td><p><strong>1</strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>null</p></td>
<td><p>null</p></td>
<td><p>null</p></td>
<td><p><strong>0</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>1</p></td>
<td><p>1</p></td>
<td><p>1</p></td>
<td><p><strong>0</strong></p></td>
<td></td>
</tr>
</tbody>
</table>

*DomDomain, nr of rows = 10*

*In earlier versions (before 7.202) a null value in one of the arguments
could result in a null value of the resulting data item*

## see also

-   argmin_uint16, a version of the argmin function resulting in a
    uint16 [data item](/data_item "wikilink")
-   argmin_uint8, a version of the argmin function resulting in a uint8
    [data item](/data_item "wikilink")
-   [argmax](/argmax "wikilink")
-   [minimum element](/min_elem "wikilink")