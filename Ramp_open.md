---
title: Ramp open
permalink: /Ramp_open/
---

*[Rescale functions](/Rescale_functions "wikilink") ramp_open*

## syntax

-   ramp_open(*startvalue*, *uptovalue*, *domainunit*)

## definition

ramp_open(*startvalue*, *uptovalue*, *domainunit*) **ramp values**,
starting with the *startvalue* [argument](/argument "wikilink") up to
the *uptovalue* [argument](/argument "wikilink").

The *uptovalue* [argument](/argument "wikilink") itself is not part of
the resulting [attribute](/attribute "wikilink").

The number of values is defined by the
[cardinality](/cardinality "wikilink") of the
[*domainunit*](/domain_unit "wikilink")
[argument](/argument "wikilink").

## applies to

unit [*domainunit*](/domain_unit "wikilink") with [value
type](/value_type "wikilink") from group CanBeDomainUnit

## since version

7.031

## example

`attribute`<uint32>` ramped (City) := `**`ramp_open`**`(0, 70, City);`

|            |
|------------|
| **ramped** |
| **0**      |
| **10**     |
| **20**     |
| **30**     |
| **40**     |
| **50**     |
| **60**     |

*domain City, nr of rows = 7*

## see also

-   [ramp](/ramp "wikilink")