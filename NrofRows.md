---
title: NrofRows
permalink: /NrofRows/
---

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