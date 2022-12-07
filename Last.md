---
title: Last
permalink: /Last/
---

*[Aggregation functions](/Aggregation_functions "wikilink") last*

## syntax

-   last(*a*)
-   last(*a*, *relation*)

## definition

-   last(*a*) results in a [parameter](/parameter "wikilink") with the
    **last** of the non [null](/null "wikilink") values of
    [attribute](/attribute "wikilink") *a*.
-   last(*a*, *relation*) results in an
    [attribute](/attribute "wikilink") with the **last** of the non
    [null](/null "wikilink") values of
    [attribute](/attribute "wikilink") *a*, grouped by
    *[relation](/relation "wikilink")*. The [domain
    unit](/domain_unit "wikilink") of the resulting
    [attribute](/attribute "wikilink") is the [values
    unit](/values_unit "wikilink") of the
    [relation](/relation "wikilink").

## applies to

1.  [attribute](/attribute "wikilink") *a* with Numeric, Point, string
    or bool [value type](/value_type "wikilink")
2.  [relation](/relation "wikilink") with [value
    type](/value_type "wikilink") of the group CanBeDomainUnit

## conditions

1.  The [values unit](/values_unit "wikilink") of the resulting[ data
    item](/_data_item "wikilink") should match with regard to [value
    type](/value_type "wikilink") and [metric](/metric "wikilink") with
    the [values unit](/values_unit "wikilink") of
    [attribute](/attribute "wikilink") a.
2.  The [domain](/domain_unit "wikilink") of
    [argument](/argument "wikilink") *a* and *relation* must match.

## since version

5.15

## example

[`parameter`](/parameter "wikilink")<uint32>` lastNrInh    := `**`last`**`(City/NrInhabitants);  result = 175`
[`parameter`](/parameter "wikilink")<string>` lastCityName := `**`last`**`(City/CityName);       result = ‘Haarlem’  `
[`parameter`](/parameter "wikilink")<bool>`   lastIsCap    := `**`last`**`(City/IsCapital);      result = False`

[`attribute`](/attribute "wikilink")<uint32>` lastNrInhRegion    (Region):= `**`last`**`(City/NrInhabitants, City/Region_rel); `
[`attribute`](/attribute "wikilink")<string>` lastCityNameRegion (Region):= `**`last`**`(City/CityName,      City/Region_rel); `
[`attribute`](/attribute "wikilink")<bool>`   lastIsCapital      (Region):= `**`last`**`(City/IsCapital,     City/Region_rel);`

|                    |               |           |                 |
|--------------------|---------------|-----------|-----------------|
| City/NrInhabitants | City/CityName | IsCapital | City/Region_rel |
| 550                | Amsterdam     | True      | 0               |
| 525                | Rotterdam     | False     | 1               |
| 300                | Utrecht       | False     | 2               |
| 500                | DenHaag       | False     | 1               |
| 200                | Eindhoven     | False     | 3               |
| 175                | Haarlem       | False     | null            |
| null               | null          | False     | 3               |

*domain City, nr of rows = 7
*

|                     |                        |                         |
|---------------------|------------------------|-------------------------|
| **lastNrInhRegion** | **lastCityNameRegion** | **lastIsCapitalRegion** |
| **550**             | **Amsterdam**          | **True**                |
| **500**             | **DenHaag**            | **False**               |
| **300**             | **Utrecht**            | **False**               |
| **200**             | **Eindhoven**          | **False**               |
| **null**            | **null**               | **False**               |

*domain Region, nr of rows = 5*

## see also

-   [first](/first "wikilink")