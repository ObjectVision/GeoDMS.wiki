---
title: Boundrange
permalink: /Boundrange/
---

*[Unit functions](/Unit_functions "wikilink") boundrange*

## syntax

-   boundrange(*unit*)

## definition

boundrange(*unit*) results in parameter with the **size of the range**
of the *unit* [argument](/argument "wikilink").

The [values unit](/values_unit "wikilink") of the resulting parameter is
the *unit* [argument](/argument "wikilink")

## applies to

-   [unit](/unit "wikilink") *unit* with Numeric or Point [value
    type](/value_type "wikilink")

## since version

5.15

## example

[`unit`](/unit "wikilink")<float32>`      domainB: nrofrows = 6;  `
[`parameter`](/parameter "wikilink")<domainB>` boundrange_domainB := `**`boundrange`**`(domainB);`

*result boundrange_domainB = 6*

## see also

-   [upperbound](/upperbound "wikilink")
-   [lowerbound](/lowerbound "wikilink")
-   [boundcenter](/boundcenter "wikilink")