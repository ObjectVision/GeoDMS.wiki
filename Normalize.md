---
title: Normalize
permalink: /Normalize/
---

*[Rescale functions](/Rescale_functions "wikilink") normalize*

## syntax

-   normalize(*a*, *mean*, *sd*)

## definition

normalize(*a*, *mean*, *sd*) scales the
[attribute](/attribute "wikilink") *a* to a [normal
distribution](https://en.wikipedia.org/wiki/Normal_distribution) with as
mean value the
[literal](https://en.wikipedia.org/wiki/Literal_(computer_programming))
or [parameter](/parameter "wikilink") *mean* and as standard deviation
the
[literal](https://en.wikipedia.org/wiki/Literal_(computer_programming))
or [parameter](/parameter "wikilink") *sd*.

The resulting [attribute](/attribute "wikilink") has a new [values
unit](/values_unit "wikilink") and the same [domain
unit](/domain_unit "wikilink") as [attribute](/attribute "wikilink")
*a*.

## description

The
[literal](https://en.wikipedia.org/wiki/Literal_(computer_programming))s
or [parameters](/parameter "wikilink") *mean* and *sd* have default
values of zero and one.

To avoid rounding off errors in the normalize calculations, use a
float32 of float64 [value type](/value_type "wikilink") for the *a*,
*mean* and *sd* [arguments](/argument "wikilink").

## conditions

The [value type](/value_type "wikilink") of
[attribute](/attribute "wikilink") *a* and
[literal](https://en.wikipedia.org/wiki/Literal_(computer_programming))s
or [parameters](/parameter "wikilink") *mean* and *sd* must match.

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<float32>` normalize_NrInh (City) := `**`normalize`**`(City/NrInhabitants, 0f, 1f);`

|                    |           |                     |
|--------------------|-----------|---------------------|
| City/NrInhabitants |           | **normalize_nrInh** |
| 550                | **1.13**  |                     |
| 525                | **0.96**  |                     |
| 300                | **-0.48** |                     |
| 500                | **0.80**  |                     |
| 200                | **-1.13** |                     |
| 175                | **-1.29** |                     |
| null               | **null**  |                     |

*domain City, nr of rows = 7*