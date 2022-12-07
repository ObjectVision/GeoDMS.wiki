---
title: Nrofrows
permalink: /Nrofrows/
---

*[Unit functions](/Unit_functions "wikilink") nrofrows*

## concept

-   [NrofRows](/NrofRows "wikilink") is a property used to configure the
    number of elements of a [domain unit](/domain_unit "wikilink")
-   nrofrows() is a function resulting in the number of elements of a
    [domain unit](/domain_unit "wikilink")

The next topics on this page describe the nrofrows() function.

## syntax

-   nrofrows(*domainunit*)
-   \#*domainunit*

## definition

nrofrows(*domainunit*) or \#*domainunit* results in a uint32
[parameter](/parameter "wikilink") with the **number of entries/elements
([cardinality](/cardinality "wikilink"))** of the
[argument](/argument "wikilink") *domainunit*.

## applies to

-   [domain unit](/domain_unit "wikilink") *domainunit* with [value
    type](/value_type "wikilink") of the group CanBeDomainUnit

## since version

5.15

## example

[`parameter`](/parameter "wikilink")<uint32>` rowsRegions := `**`nrofrows`**`(Region); `*`result`` ``=`` ``5`*
[`parameter`](/parameter "wikilink")<uint32>` rowsRegions := `**`#`**`RegionDomain;    `*`result`` ``=`` ``5`*

|              |
|--------------|
| RegionDomain |
| 0            |
| 1            |
| 2            |
| 3            |
| 4            |

*domain Region, nr of rows = 5*

## see also

-   [range](/range "wikilink")