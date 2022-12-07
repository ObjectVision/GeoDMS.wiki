---
title: Ge or rhs null
permalink: /Ge_or_rhs_null/
---

*[Ordering functions](/Ordering_functions "wikilink") greater than or
equal to or right side has null values*

## syntax

-   ge_or_rhs_null(*a*, *b*)

## definition

ge_or_rhs_null(*a*, *b*) results in a boolean [data
item](/data_item "wikilink") indicating if the values of [data
item](/data_item "wikilink") *a* are **greater than or equals to** the
corresponding values of [data item](/data_item "wikilink") *b* or if the
**values of [data item](/data_item "wikilink") *a* are null**.

## description

The comparison with missing values in [data item](/data_item "wikilink")
*a* results in the value True (except for null values in [data
item](/data_item "wikilink") *b*).

## applies to

[Data items](/data_item "wikilink") with Numeric, string or bool [value
type](/value_type "wikilink")

## conditions

1.  [Domain](/domain_unit "wikilink") of the
    [arguments](/argument "wikilink") must match or be
    [void](/void "wikilink")
    ([literals](https://en.wikipedia.org/wiki/Literal_(computer_programming))
    or [parameters](/parameter "wikilink") can be compared to [data
    items](/data_item "wikilink") of any
    [domain](/domain_unit "wikilink")).
2.  [Arguments](/argument "wikilink") must have matching:
    -   [value type](/value_type "wikilink")
    -   [metric](/metric "wikilink")

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<bool>` geAB(CDomain) := `**`ge_or_rhs_null`**`(A, B);`

<table class="wikitable" border="1">
<tr class="c434">
<td valign="top">

A

</td>
<td valign="top">

B

</td>
<td rowspan="11" class="c433" valign="top">

 

</td>
<td valign="top">

<strong>gtAB</strong>

</td>
</tr>
<tr class="c437">
<td style="text-align: right;" valign="top">

0

</td>
<td style="text-align: right;" valign="top">

0

</td>
<td valign="top">

<strong>True</strong>

</td>
</tr>
<tr class="c438">
<td style="text-align: right;" valign="top">

1

</td>
<td style="text-align: right;" valign="top">

2

</td>
<td valign="top">

<strong>False</strong>

</td>
</tr>
<tr class="c439">
<td style="text-align: right;" valign="top">

2.5

</td>
<td style="text-align: right;" valign="top">

2.5

</td>
<td valign="top">

<strong>True</strong>

</td>
</tr>
<tr class="c440">
<td style="text-align: right;" valign="top">

-100

</td>
<td style="text-align: right;" valign="top">

100

</td>
<td valign="top">

<strong>False</strong>

</td>
</tr>
<tr>
<td style="text-align: right;" valign="top">

999

</td>
<td style="text-align: right;" valign="top">

-999

</td>
<td valign="top">

<strong>True</strong>

</td>
</tr>
<tr>
<td style="text-align: right;">

null

</td>
<td style="text-align: right;">

0

</td>
<td>

<strong>False</strong>

</td>
</tr>
<tr>
<td style="text-align: right;">

null

</td>
<td style="text-align: right;">

null

</td>
<td>

<strong>False</strong>

</td>
</tr>
<tr>
<td style="text-align: right;">

0

</td>
<td style="text-align: right;">

null

</td>
<td>

<strong>True</strong>

</td>
</tr>
<tr>
<td style="text-align: right;">

null

</td>
<td style="text-align: right;">

100

</td>
<td>

<strong>False</strong>

</td>
</tr>
<tr>
<td style="text-align: right;">

100

</td>
<td style="text-align: right;">

null

</td>
<td>

<strong>True</strong>

</td>
</tr>
</table>

<em>CDomain, nr of rows = 10</em>

## see also

-   [greater than or equals to](/ge "wikilink")