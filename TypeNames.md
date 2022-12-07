---
title: TypeNames
permalink: /TypeNames/
---

*[discrete_alloc function](/Allocation_functions "wikilink"), argument
1: TypeNames*

## definition

*TypeNames* is the first [argument](/argument "wikilink") of the
discrete_alloc function.

*TypeNames* is an [attribute](/attribute "wikilink") with the name of
each land use type.

The [domain unit](/domain_unit "wikilink") of this
[attribute](/attribute "wikilink") is the set of land use types.

## applies to

[attribute](/attribute "wikilink") TypeNames with [value
type](/value_type "wikilink"): string

## conditions

The names of the land use types need to match with the name of the
[subitems](/subitem "wikilink") of the following
[arguments](/argument "wikilink") of the discrete_alloc function:

-   *[SuitabilityMaps](/SuitabilityMaps "wikilink")*
-   *[MinClaims](/MinClaims "wikilink")*
-   *[MaxClaims](/MaxClaims "wikilink")*

## since version

5.15

## example

[`unit`](/unit "wikilink")<uint8>` lu_type: nrofrows = 3`
`{ `
`   `[`attribute`](/attribute "wikilink")<string>` Name: ['Living','Working','Nature'];`
`}`