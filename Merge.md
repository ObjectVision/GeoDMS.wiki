---
title: Merge
permalink: /Merge/
---

*[Relational functions](/Relational_functions "wikilink") merge*

## syntax

-   merge(*option*,*valuesunit*, *option1values*, .. , *optionnvalues*)

## definition

merge(*option*, *valuesunit*, *option1values*, .. , *optionnvalues*)
results in a [data item](/data_item "wikilink") with the
[domain](/domain_unit "wikilink") of [data
items](/data_item "wikilink"):

-   *option*, *option1values*, .. , *optionnvalues* and as
-   *[valuesunit](/values_unit "wikilink")* the second
    [argument](/argument "wikilink"): *valuesunit*.

The resulting values are the one of the values of the set:
*option1values*, .. , *optionnvalues*.

The first [argument](/argument "wikilink") (option) indicates from which
*optionvalue* [attribute](/attribute "wikilink") the values are
selected. So an option of 0 means the values are selected from the
option1values attribute and an option of 2 means they are selected from
the option3values [attribute](/attribute "wikilink").

## applies to

-   [data items](/data_item "wikilink") with Numeric or value types

## conditions

1.  option [attribute](/attribute "wikilink") with uint8 [value
    type](/value_type "wikilink")
2.  [domain units](/domain_unit "wikilink") of all [data
    items](/data_item "wikilink") must match or be
    [void](/void "wikilink").
3.  all *optionvalues* arguments must have matching:
    -   [value type](/value_type "wikilink")
    -   [metric](/metric "wikilink")

## See Also

[Raster merge](/Raster_merge "wikilink")

## since version

7.184

## example

[`unit`](/unit "wikilink")<float32>` eur;`
[`attribute`](/attribute "wikilink")<eur>` TransportCosts (ADomain) := `**`merge`**`(TransportOption, eur, car, public, bike);`

<table>
<tbody>
<tr class="odd">
<td><p>Transport<br />
Option</p></td>
<td><p>car(eur),<br />
sequencenr: 0</p></td>
<td><p>public(eur),<br />
sequencenr: 1</p></td>
<td><p>bike(eur),<br />
sequencenr: 2</p></td>
<td></td>
<td><p><strong>Transport<br />
Costs</strong></p></td>
</tr>
<tr class="even">
<td><p>0</p></td>
<td><p>18</p></td>
<td><p>15</p></td>
<td><p>12</p></td>
<td><p><strong>18</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>2</p></td>
<td><p>28</p></td>
<td><p>25</p></td>
<td><p>22</p></td>
<td><p><strong>22</strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>1</p></td>
<td><p>38</p></td>
<td><p>35</p></td>
<td><p>32</p></td>
<td><p><strong>35</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>null</p></td>
<td><p>48</p></td>
<td><p>45</p></td>
<td><p>42</p></td>
<td><p><strong>null</strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>1</p></td>
<td><p>58</p></td>
<td><p>55</p></td>
<td><p>52</p></td>
<td><p><strong>55</strong></p></td>
<td></td>
</tr>
</tbody>
</table>

*ADomain, nr of rows = 5*