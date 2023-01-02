---
title: Combine data
permalink: /Combine_data/
---

*[Relational functions](/Relational_functions "wikilink") combine_data*

## syntax

-   combine_data (*combined_domain*, *a_rel*, *b_rel*)

## definition

combine_data(*combined_domain*, *a_rel*, *b_rel*) results in an
[attribute](/attribute "wikilink") with [index
numbers](/index_numbers "wikilink") to the *combined_domain*
[argument](/argument "wikilink"), **combining the values of [data
items](/data_item "wikilink") *a_rel*, and *b_rel*.**

## description

The first [argument](/argument "wikilink") *combined_domain* is usually
made with a [combine](/combine "wikilink") or combine_unit function.

The combine_data function results in an
[attribute](/attribute "wikilink") with an index to *combined_domain*
for each element of the domain of *a_rel* and *b_rel* by as [values
unit](/values_unit "wikilink") the first
[argument](/argument "wikilink") of the function (*domainunit*) and as
[domain unit](/domain_unit "wikilink") the [domain
unit](/domain_unit "wikilink") of [data items](/data_item "wikilink")
*a*, *b*, .. *n*.

## applies to

-   [unit](/unit "wikilink") *combined_domain* with [value
    type](/value_type "wikilink") from the group CanBeDomainUnit.
-   attributes *a_rel*, *b_rel* with [value
    type](/value_type "wikilink") from group CanBeDomainUnit.

## conditions

-   The [domain units](/domain_unit "wikilink") of the [data
    items](/data_item "wikilink") *a_rel* and *b_rel* must match (or be
    all [void](/void "wikilink")).
-   values unit of *b_rel* must match the 2<sup>nd</sup> argument of the
    *combine* or *combine_unit* with which the combined_domain has been
    defined.

## since version

7.131

## combining multiple indices

combine_data can only be used to combine two indices

When 3 (or more ) indices need to be combined, chain them:

`unit`<uint32>` BC := combine_unit(B, C);`
`unit`<uint32>` ABC:= combine_unit(A, BC); `
`attribute`<ABC>` ABC_rel(domain)l:= combine_data(ABC,  domain/A_rel, combine_data(BC, domain/B_rel, domain/C_rel));`

## example

[`unit`](/unit "wikilink")<uint32>` NHCityYear := combine(NHCity, YearDomain);`

[`attribute`](/attribute "wikilink")<NHCityYear>` NHCityYear_rel (Adomain) := `**`combine_data`**`(NHCityYear, NHCity_rel, YearDomain_rel);`

|            |                |           |      |                    |
|------------|----------------|-----------|------|--------------------|
| NHCity_rel | YearDomain_rel | NHCity    | Year | **NHCityYear_rel** |
| 0          | 0              | Amsterdam | 1995 | **0**              |
| 0          | 1              | Amsterdam | 2005 | **3**              |
| 1          | 1              | Haarlem   | 2005 | **4**              |
| 2          | 0              | Alkmaar   | 1995 | **2**              |
| 2          | 1              | Alkmaar   | 2005 | **5**              |

*ADomain, nr of rows = 5*

|      |      |            |      |
|------|------|------------|------|
| nr_1 | nr_2 | NHCityName | Year |
| 0    | 0    | Amsterdam  | 1995 |
| 0    | 1    | Amsterdam  | 2005 |
| 1    | 0    | Haarlem    | 1995 |
| 1    | 1    | Haarlem    | 2005 |
| 2    | 0    | Alkmaar    | 1995 |
| 2    | 1    | Alkmaar    | 2005 |

*domain NHCityYear, nr of rows = 6*

|             |
|-------------|
| NHCity/name |
| Amsterdam   |
| Haarlem     |
| Alkmaar     |

*domain NHCity, nr of rows = 3*

|                 |
|-----------------|
| YearDomain/Year |
| 1995            |
| 2005            |

*Yeardomain, nr of rows = 2*

## see also

full configuration example: [Overlay versus
Combine_data](/Overlay_versus_Combine_data "wikilink")