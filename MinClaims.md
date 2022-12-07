---
title: MinClaims
permalink: /MinClaims/
---

*[discrete_alloc function](/Allocation_functions "wikilink"), argument
8: MinClaims*

## definition

MinClaims is the eigth [argument](/argument "wikilink") of the
discrete_alloc function.

This [argument](/argument "wikilink") needs to refer to a
[container](/container "wikilink") with as
[subitems](/subitem "wikilink") [attributes](/attribute "wikilink") for
each land use type.

These [attributes](/attribute "wikilink") define**the minimal amount of
land units that need to be allocated** for the land use type per region.

The [values unit](/values_unit "wikilink") for these
[attributes](/attribute "wikilink") is the number of land units. The
[domain units](/domain_unit "wikilink") of these
[attributes](/attribute "wikilink") are the [domain
units](/domain_unit "wikilink") of the regions for which the claims are
available.

## applies to

The [values unit](/values_unit "wikilink") of the each MinClaim
[attribute](/attribute "wikilink") with [value
type](/value_type "wikilink"): uint32

## conditions

The names of the MinClaims [attributes](/attribute "wikilink") need to
match with the values of the TypeNames argument.

## since version

5.15

## example

[`container`](/container "wikilink")` region`
`{`
`   `[`unit`](/unit "wikilink")<uint8>` p1: nrofrows = 1;`
`   `[`unit`](/unit "wikilink")<uint8>` p2: nrofrows = 2;`
`}`
[`container`](/container "wikilink")` claim_source`
`{`
`   `[`unit`](/unit "wikilink")<float32>`      Meter      := BaseUnit('m', float32);`
`   `[`unit`](/unit "wikilink")<float32>`      Ha         := 10000.0 * Meter * Meter;`
`   `[`parameter`](/parameter "wikilink")<float32>` nrHaPerCel := 1[claim_sources/Ha];`
`   `
`   `[`container`](/container "wikilink")` p1`
`   {`
`      `[`attribute`](/attribute "wikilink")<Ha>` Nature_min (region/p1) : [12];`
`      `[`attribute`](/attribute "wikilink")<Ha>` Living_min (region/p1) :  [5];`
`   }`
`   `[`container`](/container "wikilink")` p2`
`   {`
`       `[`attribute`](/attribute "wikilink")<Ha>` Working_min (regionMaps/p2): [6,2];`
`   }`
` }`
` `[`container`](/container "wikilink")` claims_min: Using = "claim_source"`
` {`
`    `[`attribute`](/attribute "wikilink")<uint32>` Living  (region/p1) := uint32(p1/Living_min  / nrHaPerCel);`
`    `[`attribute`](/attribute "wikilink")<uint32>` Working (region/p2) := uint32(p2/Working_min / nrHaPerCel);`
`    `[`attribute`](/attribute "wikilink")<uint32>` Nature  (region/p1) := uint32(p1/Nature_min  / nrHaPerCel);`
`}`