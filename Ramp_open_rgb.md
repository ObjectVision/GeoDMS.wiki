---
title: Ramp open rgb
permalink: /Ramp_open_rgb/
---

*[Rescale functions](/Rescale_functions "wikilink") ramp_open_rgb*

## syntax

-   ramp_open_rgb(*startvalue*, *uptovalue*, *domainunit*)

## definition

ramp_open_rgb(*startvalue*, *uptovalue*, *domainunit*) **ramps rgb
values**, starting with the *startvalue*
[argument](/argument "wikilink") up to the *uptovalue*
[argument](/argument "wikilink").

The *uptovalue* [argument](/argument "wikilink") itself is not part of
the resulting [attribute](/attribute "wikilink").

The number of values is defined by the
[cardinality](/cardinality "wikilink") of the
[domainunit](/domain_unit "wikilink") [argument](/argument "wikilink").

## applies to

-   [parameters](/parameter "wikilink") *startvalue* and *uptovalue*
    with [value type](/value_type "wikilink") uint32 (often configured
    with the [rgb](/rgb "wikilink") function)
-   unit *domainunit* with [value type](/value_type "wikilink") from
    group CanBeDomainUnit

## since version

7.031

## example

[`attribute`](/attribute "wikilink")<uint32>` BrushColor (City) := `**`ramp_open_rgb`**`(rgb(255,255,0), rgb(0,255,0), City);`

|                      |
|----------------------|
| **BrushColor**       |
| **rgb(255, 255, 0)** |
| **rgb(218, 255, 0)** |
| **rgb(182, 255, 0)** |
| **rgb(145, 255, 0)** |
| **rgb(109, 255, 0)** |
| **rgb( 72, 255, 0)** |
| **rgb( 36, 255, 0)** |

*domain City, nr of rows = 7*

## see also

-   [ramp_open](/ramp_open "wikilink")
-   [ramp_rgb](/ramp_rgb "wikilink")