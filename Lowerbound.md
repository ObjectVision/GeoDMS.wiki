---
title: Lowerbound
permalink: /Lowerbound/
---

*[Unit functions](/Unit_functions "wikilink") lowerbound*

## syntax

-   lowerbound(*unit*)

## definition

lowerbound(*unit*) results in **the minimum allowed value** for the
*unit* [argument](/argument "wikilink").

If a range is configured for a *unit*, the lowerbound function results
in the minimum value of this range.

If not, the lowerbound results in the default minimum value for the
[value type](/value_type "wikilink") of the *unit*.

## applies to

-   [unit](/unit "wikilink") *unit* with Numeric or Point [value
    type](/value_type "wikilink")

## since version

5.15

## example

[`unit`](/unit "wikilink")<float32>` unit_defined            := range(float32,2.0, 7.5);`
[`unit`](/unit "wikilink")<float32>` lowerbound_unit_defined := `**`lowerbound`**`(unit_defined);`

*result lowerbound_unit_defined = 2.0*

## see also

-   [upperbound](/upperbound "wikilink")
-   [boundcenter](/boundcenter "wikilink")
-   [boundrange](/boundrange "wikilink")