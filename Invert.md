---
title: Invert
permalink: /Invert/
---

*[Relational functions](/Relational_functions "wikilink") invert*

## syntax

-   invert(*relation*)

## definition

invert(a) inverts the *[relation](/relation "wikilink")*
[argument](/argument "wikilink").

Inverting means the resulting [attribute](/attribute "wikilink") has
**as [domain unit](/domain_unit "wikilink") the [values
unit](/values_unit "wikilink") and as [values
unit](/values_unit "wikilink") the [domain
unit](/domain_unit "wikilink")** of the *relation*
[argument](/argument "wikilink").

## applies to

-   [attribute](/attribute "wikilink") *relation* with [value
    type](/value_type "wikilink") of the group CanBeDomainUnit

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<Region>` invertRegion_rel (Region) := `**`invert`**`(City/Region_rel);`

|                 |
|-----------------|
| City/Region_rel |
| 0               |
| 1               |
| 2               |
| 1               |
| 3               |
| null            |
| 3               |

*domain City, nr of rows = 7*

|                      |
|----------------------|
| **InvertRegion_rel** |
| **1**                |
| **4**                |
| **3**                |
| **7**                |
| **null**             |

*domain Region, nr of rows = 5*