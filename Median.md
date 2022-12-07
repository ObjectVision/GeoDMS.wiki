---
title: Median
permalink: /Median/
---

*[Ordering functions](/Ordering_functions "wikilink") median*

## definition

The [median](https://en.wikipedia.org/wiki/Median) of an
[attribute](/attribute "wikilink") in the [GeoDMS](/GeoDMS "wikilink")
can be calculated with the [rth_element](/rth_element "wikilink")
function, with as second [argument](/argument "wikilink") the value 0.5.

The median function in the [GeoDMS](/GeoDMS "wikilink") calculates the
middle value for each row of three given attributes.

Thus median(a, b, c) := median(a,
interval([min_elem](/min_elem "wikilink")(b, c),
[max_elem](/max_elem "wikilink")(b, c))) := a \<
[min_elem](/min_elem "wikilink")(b, c) ?
[min_elem](/min_elem "wikilink")(b, c) :
[max_elem](/max_elem "wikilink")(b, c) \< a ?
[max_elem](/max_elem "wikilink")(b, c) : a

This can be used to bind a to a given range of allowed values.

## syntax

-   median(*a*, *b*, *c*)

## conditions

1.  the [domain](/domain_unit "wikilink") of
    [arguments](/argument "wikilink") *a*, *b*, and *c* must match or be
    void.
2.  the [values unit](/values_unit "wikilink") of
    [arguments](/argument "wikilink") *a*, *b*, and *c* must match.
3.  *b* is known to be not larger than *c*.

## since version

since 2008

## example

[`attribute`](/attribute "wikilink")<uint32>` medianABC (ADomain) := `**`median`**`(A, B, C);`

<table>
<tbody>
<tr class="odd">
<td><p>A(int32),<br />
</p></td>
<td><p>B(int32),<br />
</p></td>
<td><p>C(int32),<br />
</p></td>
<td></td>
<td><p><strong>medianABC</strong></p></td>
</tr>
<tr class="even">
<td><p>0</p></td>
<td><p>1</p></td>
<td><p>2</p></td>
<td><p><strong>1</strong></p></td>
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
<td><p><strong>2</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>4</p></td>
<td><p>0</p></td>
<td><p>7</p></td>
<td><p><strong>4</strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>999</p></td>
<td><p>111</p></td>
<td><p>-5</p></td>
<td><p><strong>111</strong></p></td>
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
<td><p>0</p></td>
<td><p>null</p></td>
<td><p><strong>0</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>null</p></td>
<td><p>null</p></td>
<td><p>null</p></td>
<td><p><strong>null</strong></p></td>
<td></td>
</tr>
</tbody>
</table>

*EDomain, nr of rows = 11*

*In earlier versions (before 7.202) a null value in one of the arguments
could result in a null value of the resulting data item. This now only
occurs if all arguments have null values.* *This is a results of the
implementation of [Min elem](/Min_elem "wikilink") and [Max
elem](/Max_elem "wikilink") as functions that since then return the
minimum defined value of each row.*