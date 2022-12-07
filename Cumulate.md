---
title: Cumulate
permalink: /Cumulate/
---

*[Arithmetic functions](/Arithmetic_functions "wikilink") cumulate*

## syntax

-   cumulate(*a*)
-   cumulate(*a*, *relation*)

## definition

-   cumulate(*a*) results in an [attribute](/attribute "wikilink") with
    the **cumulation** of the non [null](/null "wikilink") values of
    [attribute](/attribute "wikilink") *a*.
-   cumulate(*a*, *relation*) results in an
    [attribute](/attribute "wikilink") with the **cumulation** of the
    non [null](/null "wikilink") values of
    [attribute](/attribute "wikilink") *a*, grouped by the
    *[relation](/relation "wikilink")*.The [domain
    unit](/domain_unit "wikilink") of the resulting
    [attribute](/attribute "wikilink") is the [values
    unit](/values_unit "wikilink") of the relation attribute.

## description

1.  For [domain units](/domain_unit "wikilink") with [index
    numbers](/index_numbers "wikilink") starting from 0 (default),
    *cumulate(const(1, domainunit, uint32)) - 1* is synonym for
    *[id](/id "wikilink")([domain unit](/domain_unit "wikilink"))*. It
    is advised to use the [id](/id "wikilink") function in such a case.
2.  There is no *id(domainunit, relation)* function, use
    *cumulate(const(1, domainunit, uint32), relation) - 1* to calculate
    [index numbers](/index_numbers "wikilink") for each entry in the
    [relation](/relation "wikilink") [domain](/domain_unit "wikilink").

## applies to

-   [Attribute](/attribute "wikilink") a with Numeric [value
    type](/value_type "wikilink")
-   [Relation attribute](/relation "wikilink") with [value
    type](/value_type "wikilink") of the group CanBeDomainUnit

## conditions

1.  The [values unit](/values_unit "wikilink") of the resulting [data
    item](/data_item "wikilink") should match with regard to [value
    type](/value_type "wikilink") and [metric](/metric "wikilink") with
    the [values unit](/values_unit "wikilink") of
    [attribute](/attribute "wikilink") a.
2.  The [domain](/domain_unit "wikilink") of
    [arguments](/argument "wikilink") a and relation must match.

## since version

6.061

## example

[`attribute`](/attribute "wikilink")<uint32>` cumulateNrInh       (City) := `**`cumulate`**`(City/NrInhabitants);`
[`attribute`](/attribute "wikilink")<uint32>` cumulateNrInhRegion (City) := `**`cumulate`**`(City/NrInhabitants, City/Region_rel);`

|                    |                 |                   |                         |
|--------------------|-----------------|-------------------|-------------------------|
| City/NrInhabitants | City/Region_rel | **cumulateNrInh** | **cumulateNrInhRegion** |
| 550                | 0               | **550**           | **550**                 |
| 525                | 1               | **1075**          | **525**                 |
| 300                | 2               | **1375**          | **300**                 |
| 500                | 1               | **1875**          | **1025**                |
| 200                | 3               | **2075**          | **200**                 |
| 175                | null            | **2250**          | **null**                |
| null               | 3               | **2250**          | **200**                 |

*domain City, nr of rows = 7*