---
title: Ramp
permalink: /Ramp/
---

*[Rescale functions](/Rescale_functions "wikilink") ramp*

## syntax

-   ramp(*startvalue*, *endvalue*, *domainunit*)

## definition

ramp(*startvalue*, *endvalue*, *domainunit*) **ramps values**, starting
with the *startvalue* [argument](/argument "wikilink") and ending with
the *endvalue* [argument](/argument "wikilink").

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

`attribute`<uint32>` ramped (City) := `**`ramp`**`(0, 70, City);`

|            |
|------------|
| **ramped** |
| **0**      |
| **11**     |
| **23**     |
| **35**     |
| **46**     |
| **58**     |
| **70**     |

*domain City, nr of rows = 7*

## see also

-   [ramp_open](/ramp_open "wikilink")