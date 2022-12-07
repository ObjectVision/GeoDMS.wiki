---
title: Upperbound
permalink: /Upperbound/
---

*[Unit functions](/Unit_functions "wikilink") upperbound*

## syntax

-   upperbound(*unit*)

## definition

upperbound(*unit*) results in **the maximum allowed value** for the
*unit* [argument](/argument "wikilink").

If a range is configured for a *unit*, the upperbound function results
in the maximum value of this range.

If not, the upperbound results in the default maximum value for the
[value type](/value_type "wikilink") of the *unit*.

## applies to

-   [unit](/unit "wikilink") *unit* with Numeric or Point [value
    type](/value_type "wikilink")

## since version

5.15

## example

[`unit`](/unit "wikilink")<float32>` unit_defined            := range(float32,2.0, 7.5);`
[`unit`](/unit "wikilink")<float32>` upperbound_unit_defined := `**`upperbound`**`(unit_defined);`

*result upperbound_unit_defined = 7.5*

## see also

-   [lowerbound](/lowerbound "wikilink")
-   [boundcenter](/boundcenter "wikilink")
-   [boundrange](/boundrange "wikilink")