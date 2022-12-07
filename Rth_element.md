---
title: Rth element
permalink: /Rth_element/
---

*[Aggregation functions](/Aggregation_functions "wikilink") rth_element*

## syntax

-   rth_element(*a*,*r*)
-   rth_element(*a*, *r*, *relation*)

## definition

-   rth_element(*a*, *r*) results in a
    [parameter](/parameter "wikilink") with the **r \* (n-1)th element**
    of the ascending sorted [data item](/data_item "wikilink") *a* (n =
    number of elements).
-   rth_element(*a*, *r*, *relation*) results in an
    [attribute](/attribute "wikilink") with the **r \* (n-1)th
    elements** of the ascending sorted [data
    item](/data_item "wikilink") a, grouped by
    [relation](/relation "wikilink") (n = number of elements within a
    partition). The [domain unit](/domain_unit "wikilink") of the result
    is the [values unit](/values_unit "wikilink") of the
    [relation](/relation "wikilink"). The [values
    unit](/values_unit "wikilink") of the result should match the
    [values unit](/values_unit "wikilink") of
    [attribute](/attribute "wikilink") *a*.

## description

-   If r\*(n-1) is not an integer, a weighted mean is calculated from
    the values that relate to the two nearest indices.
-   With r = 0.5, the function results in the
    [median](/median "wikilink") of [data
    item](/data_item "wikilink")*a*.

## applies to

-   [attribute](/attribute "wikilink") *a* with Numeric, uint2, uint4 or
    bool [value type](/value_type "wikilink")
-   [data item](/data_item "wikilink") *r* with float32 [value
    type](/value_type "wikilink")
-   *[relation](/relation "wikilink")* with [value
    type](/value_type "wikilink") of the group CanBeDomainUnit

## conditions

1.  The [values unit](/values_unit "wikilink") of the resulting [data
    item](/data_item "wikilink") should match with regard to [value
    type](/value_type "wikilink") and [metric](/metric "wikilink") with
    the [values unit](/values_unit "wikilink") of
    [attribute](/attribute "wikilink")*a*.
2.  The [domain](/domain_unit "wikilink") of
    [arguments](/argument "wikilink") *a* and *relation* must match
3.  The [domain](/domain_unit "wikilink") of
    [argument](/argument "wikilink") *r* must be the same as the result
    domain or *r* must be a parameter.

## since version

5.61

## example

[`parameter`](/parameter "wikilink")<uint32>`  rth_elementNrInh := `**`rth_element`**`(City/NrInhabitants, 0.5f); result = 400`
[`attribute`](/attribute "wikilink")<float32>` rth_elementNrInhRegion (Region) := `
`  `**`rth_element`**`(`
`      City/NrInhabitants`
`     ,0.5f`
`     ,City/Region_rel`
`  );`

|                    |                 |
|--------------------|-----------------|
| City/NrInhabitants | City/Region_rel |
| 550                | 0               |
| 525                | 1               |
| 300                | 2               |
| 500                | 1               |
| 200                | 3               |
| 175                | null            |
| null               | 3               |

*domain City, nr of rows = 7*

|                            |
|----------------------------|
| **rth_elementNrInhRegion** |
| **550**                    |
| **512**                    |
| **300**                    |
| **200**                    |
| **null**                   |

*domain Region, nr of rows = 5*

## **see also**

-   [nth_element](/nth_element "wikilink")
-   [nth_element_weighted](/nth_element_weighted "wikilink")