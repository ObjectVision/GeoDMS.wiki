---
title: PartioningName
permalink: /PartioningName/
---

*[discrete_alloc function](/Allocation_functions "wikilink"), argument
5: PartioningName*

## definition

*PartioningName* is the fifth [argument](/argument "wikilink") of the
discrete_alloc function.

*PartioningName* is an [attribute](/attribute "wikilink") that maps each
PartioningAttribute to a [partioning](/relation "wikilink") name

The [domain unit](/domain_unit "wikilink") of this
[attribute](/attribute "wikilink") is the set of land use types.

## applies

-   [attribute](/attribute "wikilink") *PartioningName* with [value
    type](/value_type "wikilink"): string.

## since version

5.15

## example

[`unit`](/unit "wikilink")<uint8>` lu_type: nrofrows = 3`
`{ `
`   `[`attribute`](/attribute "wikilink")<string>` PartioningName: ['Living','Working','Nature'];`
`}`