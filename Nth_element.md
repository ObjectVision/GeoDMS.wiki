---
title: Nth element
permalink: /Nth_element/
---

*[Aggregation functions](/Aggregation_functions "wikilink") nth_element*

## syntax

-   nth_element(*a*, *n*)
-   nth_element(*a*, *n*, *relation*)

## definition

-   nth_element(*a*, *n*) results in a
    [parameter](/parameter "wikilink") with the **nth element of the
    ascending sorted attribute** *a*.
-   nth_element(*a*, *n*, *relation*) results in an
    [attribute](/attribute "wikilink") with the **nth elements of the
    ascending sorted attribute** *a*, grouped by
    *[relation](/relation "wikilink")*. The [domain
    unit](/domain_unit "wikilink") of the resulting
    [attribute](/attribute "wikilink") is the [values
    unit](/values_unit "wikilink") of the
    [relation](/relation "wikilink").

## applies to

-   [attribute](/attribute "wikilink") *a* with Numeric, uint2, uint4 or
    bool [value type](/value_type "wikilink")
-   [data item](/data_item "wikilink") *n* with uint32 [value
    type](/value_type "wikilink")
-   *[relation](/relation "wikilink")* with [value
    type](/value_type "wikilink") of the group CanBeDomainUnit

## conditions

1.  The [values unit](/values_unit "wikilink") of the resulting [data
    item](/data_item "wikilink") should match with regard to [value
    type](/value_type "wikilink") and [metric](/metric "wikilink") with
    the [values unit](/values_unit "wikilink") of
    [attribute](/attribute "wikilink") *a*
2.  The [domain](/domain_unit "wikilink") of
    [arguments](/argument "wikilink") *a* and *relation* must match,
3.  The [domain](/domain_unit "wikilink") of
    [argument](/argument "wikilink") *n* must be the same as the result
    [domain](/domain_unit "wikilink") or *n* must be a parameter.

## since version

5.61

## example

[`parameter`](/parameter "wikilink")<uint32>`  nth_elementNrInh                := `**`nth_element`**`(City/NrInhabitants, 2); result = 300 `
[`attribute`](/attribute "wikilink")<float32>` nth_elementNrInhRegion (Region) := `
`  `**`nth_element`**`(`
`       City/NrInhabitants`
`     , 0,`
`     , City/Region_rel`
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
| **nth_elementNrInhRegion** |
| **550**                    |
| **500**                    |
| **300**                    |
| **200**                    |
| **null**                   |

*domain Region, nr of rows = 5*

## see also

-   [nth_element_weighted](/nth_element_weighted "wikilink")
-   [rth_element](/rth_element "wikilink")