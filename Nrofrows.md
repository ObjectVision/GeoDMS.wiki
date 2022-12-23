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



## property

NrofRows is a [property](/property "wikilink") configured for a [domain
unit](/domain_unit "wikilink"), to inform the
[GeoDMS](/GeoDMS "wikilink") about the number of elements/entries of the
domain. This number is also called the
[cardinality](/cardinality "wikilink").

For [domain units](/domain_unit "wikilink") with data read from external
[storages](/StorageManager "wikilink") or with an
[expression](/expression "wikilink"), the number of elements is
read/calculated. So for these [domain units](/domain_unit "wikilink")
this NrOfRows [property](/property "wikilink") does not have to be
configured.

The [range](/range "wikilink") function can be used as alternative for
the NrOfRows [property](/property "wikilink") and offers more
functionality, for example to non zero based [domain
units](/domain_unit "wikilink").

## configuration

The NrofRows [property](/property "wikilink"), due to historical
reasons, has a little different syntax (no double quotes) as a normal
[property](/property "wikilink"), see the example

[`unit`](/unit "wikilink")<uint8>`WeekDays: NrofRows = 7`
`{`
`    `[`attribute`](/attribute "wikilink")<string>` label : ['sunday','Monday','Tuesday','Wednesday','Thursday','Friday','saturday'];`
`}`
