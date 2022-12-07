---
title: Ramp rgb
permalink: /Ramp_rgb/
---

*[Rescale functions](/Rescale_functions "wikilink") ramp_rgb*

## syntax

-   ramp_rgb(*startvalue*, *endvalue*, *domainunit*)

## definition

ramp_rgb(*startvalue*, *endvalue*, *domainunit*) **ramps rgb values**,
starting with the *startvalue* [argument](/argument "wikilink") and
ending with the *endvalue* [argument](/argument "wikilink").

The number of values is defined by the
[cardinality](/cardinality "wikilink") of the
[domainunit](/domain_unit "wikilink") [argument](/argument "wikilink").

## applies to

-   [parameters](/parameter "wikilink") *startvalue* and *endvalue* with
    [value type](/value_type "wikilink") uint32 (often configured with
    the [rgb](/rgb "wikilink") function)
-   unit *domainunit* with [value type](/value_type "wikilink") from
    group CanBeDomainUnit

## since version

7.031

## example

`attribute`<uint32>` BrushColor (City) := `**`ramp_rgb`**`(rgb(0,255,0), rgb(0,0,255), City);`

|                       |
|-----------------------|
| **BrushColor**        |
| **rgb( 0, 255, 0)**   |
| **rgb( 0, 212, 42)**  |
| **rgb( 0, 170, 85)**  |
| **rgb( 0, 127, 127)** |
| **rgb( 0, 85, 170)**  |
| **rgb( 0, 42, 212)**  |
| **rgb( 0, 0, 255)**   |

*domain City, nr of rows = 7*

## see also

-   [ramp](/ramp "wikilink")