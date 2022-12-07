---
title: First
permalink: /First/
---

*[Aggregation functions](/Aggregation_functions "wikilink") first*

## syntax

-   first(*a*)
-   first(*a*, *relation*)

## definition

-   first(*a*) results in a [parameter](/parameter "wikilink") with the
    **first** of the non [null](/null "wikilink") values of
    [attribute](/attribute "wikilink") *a*.
-   first(*a*, *relation*) results in an
    [attribute](/attribute "wikilink") with the **first** of the non
    [null](/null "wikilink") values of
    [attribute](/attribute "wikilink") *a*, grouped by
    *[relation](/relation "wikilink")*. The [domain
    unit](/domain_unit "wikilink") of the resulting
    [attribute](/attribute "wikilink") is the [values
    unit](/values_unit "wikilink") of the
    [relation](/relation "wikilink").

## applies to

-   [attribute](/attribute "wikilink") *a* with Numeric, Point, string
    or bool [value type](/value_type "wikilink")
-   *[relation](/relation "wikilink")* with [value
    type](/value_type "wikilink") of the group CanBeDomainUnit

## conditions

1.  The [values unit](/values_unit "wikilink") of the resulting[ data
    item](/_data_item "wikilink") should match with regard to [value
    type](/value_type "wikilink") and [metric](/metric "wikilink") with
    the [values unit](/values_unit "wikilink") of
    [attribute](/attribute "wikilink") *a*.
2.  The [domain](/domain_unit "wikilink") of
    [argument](/argument "wikilink") *a* and *relation* must match.

## since version

5.15

## example

[`parameter`](/parameter "wikilink")<uint32>` firstNrInh    := `**`first`**`(City/NrInhabitants);  result = 550`
[`parameter`](/parameter "wikilink")<string>` firstCityName := `**`first`**`(City/CityName);       result = ‘Amsterdam’  `
[`parameter`](/parameter "wikilink")<bool>`   firstIsCap    := `**`first`**`(City/IsCapital);      result = True`

[`attribute`](/attribute "wikilink")<uint32>` firstNrInhRegion    (Region) := `**`first`**`(City/NrInhabitants, City/Region_rel); `
[`attribute`](/attribute "wikilink")<string>` firstCityNameRegion (Region) := `**`first`**`(City/CityName,      City/Region_rel); `
[`attribute`](/attribute "wikilink")<bool>`   firstIsCapital      (Region) := `**`first`**`(City/IsCapital,     City/Region_rel);`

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

*domain City, nr of rows = 7*

|                      |                         |                          |
|----------------------|-------------------------|--------------------------|
| **firstNrInhRegion** | **firstCityNameRegion** | **firstIsCapitalRegion** |
| **550**              | **Amsterdam**           | **True**                 |
| **525**              | **Rotterdam**           | **False**                |
| **300**              | **Utrecht**             | **False**                |
| **200**              | **Eindhoven**           | **False**                |
| **null**             | **null**                | **False**                |

*domain Region, nr of rows = 5*

## see also

-   [last](/last "wikilink")