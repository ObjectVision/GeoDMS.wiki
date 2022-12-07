---
title: Nth element weighted
permalink: /Nth_element_weighted/
---

*[Aggregation functions](/Aggregation_functions "wikilink")
nth_element_weighted*

## syntax

-   nth_element_weighted(*rank*, *targetweight*, *weight*)
-   nth_element_weighted(*rank*, *targetweight*, *weight*, *relation*)

## definition

-   nth_element_weighted(*rank*, *targetweight*, *weight*) results in a
    [parameter](/parameter "wikilink") with a **rank value**. To
    calculate this rank value, first the sort order of the *weight*
    [argument](/argument "wikilink") is determined by sorting the *rank*
    [attribute](/attribute "wikilink") ascending. The *weight* values
    are now cumulated according to this sort order until the value of
    the [parameter](/parameter "wikilink") with the *targetweight* is
    reached. The rank value for this element is the result of the
    nth_element_weighted function.
-   nth_element_weighted(*rank*, *targetweight*, *weight*, *relation*)
    results in an [attribute](/attribute "wikilink") with **rank
    values**, calculated as described above, grouped by
    *[relation](/relation "wikilink")*. The [domain
    unit](/domain_unit "wikilink") of the resulting
    [attribute](/attribute "wikilink") is the [values
    unit](/values_unit "wikilink") of the
    [relation](/relation "wikilink").

## applies to

-   [attribute](/attribute "wikilink") *rank* with Numeric [value
    type](/value_type "wikilink")
-   [data item](/data_item "wikilink") *targetweight* with float32 or
    float64 [value type](/value_type "wikilink")
-   [attribute](/attribute "wikilink") *weight* with float32 or float64
    [value type](/value_type "wikilink")
-   *[relation](/relation "wikilink")* with [value
    type](/value_type "wikilink") of the group CanBeDomainUnit

## conditions

-   The [values unit](/values_unit "wikilink") of the
    [arguments](/argument "wikilink") *targetweight* and *weight* must
    match and only contain positive values.
-   The [domain unit](/domain_unit "wikilink") of the
    [arguments](/argument "wikilink") *rank*, *weight* and *relation*
    must match.
-   In variant 2 the [domain](/domain_unit "wikilink") of the
    *targetweight* [argument](/argument "wikilink") must match with the
    [domain](/domain_unit "wikilink") of the [values
    unit](/values_unit "wikilink") of the
    *[relation](/relation "wikilink")*
    ([literals](https://en.wikipedia.org/wiki/Literal_(computer_programming))
    or [parameters](/parameter "wikilink") can be used as [data
    items](/data_item "wikilink") of any
    [domain](/domain_unit "wikilink")).

## since version

5.95

## example

[`parameter`](/parameter "wikilink")<uint32>` nth_element_weighted_NrInh :=`
`   `**`nth_element_weighted`**`(`
`       City/Ranking`
`      ,1800f`
`      ,float32(City/nrInhabitants)`
`   ); result = 9`

[`attribute`](/attribute "wikilink")<float32>` nth_element_weighted_NrInhRegion (Region) := `
`   `**`nth_element_weighted`**`(`
`       City/Ranking`
`      ,400f`
`      ,float32(City/nrInhabitants)`
`      ,City/Region_rel`
`    );`

|              |                    |                 |
|--------------|--------------------|-----------------|
| City/Ranking | City/NrInhabitants | City/Region_rel |
| 1            | 550                | 0               |
| 3            | 525                | 1               |
| 6            | 300                | 2               |
| 9            | 500                | 1               |
| 10           | 200                | 3               |
| 21           | 175                | null            |
| 50           | null               | 3               |

*domain City, nr of rows = 7*

<table>
<tbody>
<tr class="odd">
<td><p><strong>nth_element_weighted_NrInhRegion</strong></p></td>
</tr>
<tr class="even">
<td><p><strong>1</strong></p></td>
</tr>
<tr class="odd">
<td><p><strong>3</strong></p></td>
</tr>
<tr class="even">
<td><p><strong>null (6 in versions before 7.022)<br />
</strong></p></td>
</tr>
<tr class="odd">
<td><p><strong>null</strong></p></td>
</tr>
<tr class="even">
<td><p><strong>null</strong></p></td>
</tr>
</tbody>
</table>

*domain Region, nr of rows = 5*

## see also

-   [nth_element](/nth_element "wikilink")
-   [rth_element](/rth_element "wikilink")