---
title: Rescale
permalink: /Rescale/
---

*[Rescale functions](/Rescale_functions "wikilink") rescale*

## syntax

-   rescale(*a*, *min*, *max*)

## definition

rescale(*a*, *min*, *max*) **scales** the
[attribute](/attribute "wikilink") *a* **between** the
[literal](https://en.wikipedia.org/wiki/Literal_(computer_programming))/[parameter](/parameter "wikilink")
***min***value and the
[literal](https://en.wikipedia.org/wiki/Literal_(computer_programming))/[parameter](/parameter "wikilink")***max***
value.

The relative differences between the values in the new distribution are
similar to the original distribution.

The resulting [attribute](/attribute "wikilink") has a new [values
unit](/values_unit "wikilink") and the same [domain
unit](/domain_unit "wikilink") as [attribute](/attribute "wikilink")
*a*.

## description

To avoid rounding off errors in the rescale calculation, use a float32
of float64 [value type](/value_type "wikilink") for the *a*, *min* and
*max* [arguments](/argument "wikilink").

Be cautious in using rescales. The [values
unit](/values_unit "wikilink")/[metric](/metric "wikilink") of the
original [attribute](/attribute "wikilink") get's lost, less checks can
be applied and the results become more difficult to interpret.

## conditions

The [value type](/value_type "wikilink") of
[attribute](/attribute "wikilink") *a* and
[literal](https://en.wikipedia.org/wiki/Literal_(computer_programming))/[parameter](/parameter "wikilink")
*min* and *max* must match.

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<float32>` rescale_NrInh (City) := `**`rescale`**`(City/NrInhabitants, 0f, 1f);`

|                    |          |                   |
|--------------------|----------|-------------------|
| City/NrInhabitants |          | **rescale_nrInh** |
| 550                | **1**    |                   |
| 525                | **0.93** |                   |
| 300                | **0.33** |                   |
| 500                | **0.87** |                   |
| 200                | **0.07** |                   |
| 175                | **0**    |                   |
| null               | **null** |                   |

*domain City, nr of rows = 7*