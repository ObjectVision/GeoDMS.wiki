---
title: Arc length
permalink: /Arc_length/
---

*[Geometric functions](/Geometric_functions "wikilink") arc_length*

## syntax

-   arc_length(*arc_poly_dataitem*, *valuesunit of coordinate system*)

## definition

arc_length(*arc_poly_dataitem*, *valuesunit*) calculates the **length**
of an [arc](/arc "wikilink") or the **outline** of a
[polygon](/polygon "wikilink") [data item](/data_item "wikilink")
*arc_poly_dataitem*.

The resulting [values unit](/values_unit "wikilink") is configured as
second [argument](/argument "wikilink"). This gives an interpretation to
the resulting values. It does not convert them. For example, if the
coordinate system is in meters, then the resulting output are meter, but
you should also configure it to be interpreted as meters. If you want
kilometers as output, you'll have to manually convert it to km.

## description

The definition of the **outline** of a polygon is only equal to the
[perimeter](/wikipedia:Perimeter "wikilink") if the polygon has no
islands and lakes.

In case a polygon consits of multiple rings, the outline also contains
the artificial lines needed to relate the rings, see
[polygon](/polygon "wikilink") data model.

If you want to calculate the
[perimeter](/wikipedia:Perimeter "wikilink"), use a [split
polygon](/split_polygon "wikilink") function first to make different
polygons for all exterior rings (the outline of the lakes are still a
part of the calculated arc_lenght).

## applies to

-   [arc](/arc "wikilink") or [polygon](/polygon "wikilink") [data
    item](/data_item "wikilink") *arc_poly_dataitem* with fpoint or
    dpoint [value type](/value_type "wikilink") and
    [composition](/composition "wikilink") type arc or polygon.

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<meter>` road_length (Road) := `**`arc_length`**`(road/geometry, meter);`

<table class="wikitable" border="1">
<tr class="c434">
<td valign="top">

road/geometry

</td>
<td class="c433" rowspan="4" valign="top">

 

</td>
<td valign="top">

<strong>road_length</strong>

</td>
</tr>
<tr class="c437">
<td valign="top">

{2 {399246, 112631}{398599, 111866}}

</td>
<td style="text-align: right;" valign="top">

<strong>1001.92</strong>

</td>
</tr>
<tr class="c438">
<td valign="top">

{3 {398599, 111866}{399495, 111924} {401801,111524}}

</td>
<td style="text-align: right;" valign="top">

<strong>3238.31</strong>

</td>
</tr>
<tr class="c439">
<td valign="top">

{2 {401529, 114921}{398584, 114823}}

</td>
<td style="text-align: right;" valign="top">

<strong>2946.63</strong>

</td>
</tr>
</table>

<em>domain Road, nr of rows = 3</em>