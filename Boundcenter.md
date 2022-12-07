---
title: Boundcenter
permalink: /Boundcenter/
---

*[Unit functions](/Unit_functions "wikilink") boundcenter*

## syntax

-   boundcenter(*unit*)

## definition

boundcenter(*unit*) results in **the mean value** for the *unit*
[argument](/argument "wikilink").

If a range is configured for a *unit*, the boundcenter function results
in the minimum value of this range.

If not, the boundcenter results in the default minimum value for the
[value type](/value_type "wikilink") of the *unit*.

## applies to

-   [unit](/unit "wikilink") *unit* with Numeric or Point [value
    type](/value_type "wikilink")

## since version

5.15

## example

[`unit`](/unit "wikilink")<float32>` unit_defined             := range(float32, 2.0, 7.5);`
[`unit`](/unit "wikilink")<float32>` boundcenter_unit_defined := `**`boundcenter`**`(unit_defined);`

*result boundcenter_unit_defined = 2.0*

## see also

-   [upperbound](/upperbound "wikilink")
-   [lowerbound](/lowerbound "wikilink")
-   [boundrange](/boundrange "wikilink")