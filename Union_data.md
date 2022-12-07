---
title: Union data
permalink: /Union_data/
---

*[Relational functions](/Relational_functions "wikilink") union_data*

## syntax

-   union_data(*[domainunit](/domain_unit "wikilink")*, *a*, *b*, ..
    *n*)

## definition

union_data(*[domainunit](/domain_unit "wikilink")*, *a*, *b*, .. *n*)
results in a new [attribute](/attribute "wikilink") with as [domain
unit](/domain_unit "wikilink") the first
[argument](/argument "wikilink"): *domainunit*.

The resulting [attribute](/attribute "wikilink") contains **the values
of the [data items](/data_item "wikilink") *a*, *b*, .., *n***.

## description

The first [argument](/argument "wikilink") *domainunit*, is often made
with the [union_unit](/union_unit "wikilink") function.

The union_data function results in an attribute with as [values
unit](/values_unit "wikilink") the [values
units](/values_unit "wikilink") of [data items](/data_item "wikilink")
*a*, *b*, ..*n* and as [domain unit](/domain_unit "wikilink") the first
[argument](/argument "wikilink") of the function (*domainunit*).

union_data(*newdomain*, *att_old_domain*) can be used to convert
[attributes](/attribute "wikilink") from a source to a target [domain
unit](/domain_unit "wikilink").

## applies to

-   [unit](/unit "wikilink") *domainunit* with [value
    type](/value_type "wikilink") from the group CanBeDomainUnit
-   [data items](/data_item "wikilink") *a*, *b*, ... *n* with Numeric,
    Point, uint2, uint4, bool or string [value
    type](/value_type "wikilink")

## conditions

-   The [values unit](/values_unit "wikilink") of [data
    items](/data_item "wikilink") *a*, *b*, ... *n* must match.

## since version

5.15

## example

[`unit`](/unit "wikilink")<uint32>` HollandCity := union_unit(NHCity, ZHCity)`
`{ `
`   `[`attribute`](/attribute "wikilink")<string>` name := `**`union_data`**`(., NHCity/name, ZH/City/name); `
`}`

|                      |
|----------------------|
| **HollandCity/name** |
| **Amsterdam**        |
| **Haarlem**          |
| **Alkmaar**          |
| **Rotterdam**        |
| **DenHaag**          |
| **Leiden**           |
| **Dordrecht**        |
| **Leiden**           |

*domain HollandCity, nr of rows = 8*

|             |
|-------------|
| NHCity/name |
| Amsterdam   |
| Haarlem     |
| Alkmaar     |

*domain NHCity, nr of rows = 3*

|             |
|-------------|
| ZHCity/name |
| Rotterdam   |
| DenHaag     |
| Leiden      |
| Dordrecht   |
| Leiden      |

*domain ZHCity, nr of rows = 5*

## see also

-   [union_unit](/union_unit "wikilink")