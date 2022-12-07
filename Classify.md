---
title: Classify
permalink: /Classify/
---

*[Classify functions](/Classify_functions "wikilink") classify*

## syntax

-   classify(''a, ClassBreak)

## definition

classify(*a*, *ClassBreak*) results in a **classified data item** with
the [index numbers](/index_numbers "wikilink") of the [domain
unit](/domain_unit "wikilink") of [data item](/data_item "wikilink")
ClassBreak. The resulting [data item](/data_item "wikilink") has the
same [domain unit](/domain_unit "wikilink") as [data
item](/data_item "wikilink") a.

## applies to

-   *a*: numeric [data item](/data_item "wikilink") with Numeric [value
    type](/value_type "wikilink") to be classified.
-   *ClassBreak*: [data item](/data_item "wikilink") with Numeric [value
    type](/value_type "wikilink"), used to classify the data. The
    ClassBreak [data item](/data_item "wikilink") contains the start
    value of each class. The end value of is derived from the ClassBreak
    value of the next class. The last class is always open.

## conditions

The [values units](/values_unit "wikilink") of
[arguments](/argument "wikilink") *a* and *ClassBreak* must match.

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<m_5K>` classifyNrInh (DistrictDomain) := `**`classify`**`(NrInh, inh_4K/ClassBreaks);`

<table>
<tbody>
<tr class="odd">
<td><p>NrInh</p></td>
<td></td>
<td><p><strong>ClassifyNrInh</strong></p></td>
</tr>
<tr class="even">
<td><p>550</p></td>
<td><p><strong>2</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>1025</p></td>
<td><p><strong>3</strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>300</p></td>
<td><p><strong>2</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>200</p></td>
<td><p><strong>1</strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>0</p></td>
<td><p><strong>0</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>null</p></td>
<td><p><strong>null</strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>300</p></td>
<td><p><strong>2</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>2</p></td>
<td><p><strong>0</strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>20</p></td>
<td><p><strong>0</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>55</p></td>
<td><p><strong>0<br />
</strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>860</p></td>
<td><p><strong>3</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>1025</p></td>
<td><p><strong>3</strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>1025</p></td>
<td><p><strong>3</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>100</p></td>
<td><p><strong>1</strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>750</p></td>
<td><p><strong>2</strong></p></td>
<td></td>
</tr>
</tbody>
</table>

*Table District, nr of rows = 15*

|                    |
|--------------------|
| inh_4K/ClassBreaks |
| 0                  |
| 100                |
| 300                |
| 800                |

*Table inh_4K, nr of rows = 4*