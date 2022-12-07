---
title: AtomicRegions
permalink: /AtomicRegions/
---

*[discrete_alloc function](/Allocation_functions "wikilink"), argument
6: AtomicRegions*

## definition

*AtomicRegions* is the sixth [argument](/argument "wikilink") of the
discrete_alloc function.

*AtomicRegions* is a **[domain unit](/domain_unit "wikilink") defining
the set of atomic regions**.

It contains [attributes](/attribute "wikilink") for each
*[PartioningAttribute](/PartioningAttribute "wikilink")* that define to
which region each atomic region belongs for that
*[PartioningAttribute](/PartioningAttribute "wikilink")*.

## description

The overlay function is used to derive a *AtomicRegions*
[unit](/unit "wikilink") with the set of relevant
[subitems](/subitem "wikilink") for the discrete_alloc function, see the
example.

## applies to

[unit](/unit "wikilink") AtomicRegions with [value
types](/value_type "wikilink"):

-   [uint8](/uint8 "wikilink") or
-   [uint16](/uint16 "wikilink")

## applies to

The names of the regions ([subitems](/subitem "wikilink") of the third
[argument](/argument "wikilink") of the [overlay](/overlay "wikilink")
function) need to match with the values of the
[PartioningName](/PartioningName "wikilink")
[argument](/argument "wikilink").

## since version

5.15

## example

[`unit`](/unit "wikilink")<uint8>` lu_type: nrofrows = 3`
`{ `
`   `[`attribute`](/attribute "wikilink")<string>` PartioningName: ['Living','Working','Nature'];`
`}`
[`container`](/container "wikilink")` regionSets`
`{`
`   `[`attribute`](/attribute "wikilink")<regMaps/p1>` Nature  (DomainGrid) := regMaps/p1Map;`
`   `[`attribute`](/attribute "wikilink")<regMaps/p1>` Living  (DomainGrid) := regMaps/p1Map;`
`   `[`attribute`](/attribute "wikilink")<regMaps/p2>` Working (DomainGrid) := regMaps/p2Map;`
`}`
[`unit`](/unit "wikilink")<uint16>` AtomicRegions := overlay(lu_type/PartioningName, DomainGrid, regionSets);`