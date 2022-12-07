---
title: PartioningAttribute
permalink: /PartioningAttribute/
---

*[discrete_alloc function](/Allocation_functions "wikilink"), argument
4: PartioningAttribute*

## definition

*PartioningAttribute* is the fourth [argument](/argument "wikilink") of
the discrete_alloc function.

*PartioningAttribute* is an [attribute](/attribute "wikilink") with the
[index number](/index_numbers "wikilink") of each land use type.

The [domain unit](/domain_unit "wikilink") of this
[attribute](/attribute "wikilink") is the set of land use types.

## applies

-   [attribute](/attribute "wikilink") *PartioningAttribute* with [value
    type](/value_type "wikilink"): uint8

## since version

5.15

## example

[`unit`](/unit "wikilink")<uint8>` lu_type: nrofrows = 3`
`{ `
`   `[`attribute`](/attribute "wikilink")<lu_type>` partioning := id(lu_type);`
`}`