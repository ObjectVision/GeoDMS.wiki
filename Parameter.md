---
title: Parameter
permalink: /Parameter/
---

Parameters are [data items](/data_item "wikilink") referring to one
value. No [domain unit](/domain_unit "wikilink") needs to be configured.

## syntax

\- Start with the keyword: **parameter**

\- Configure between the less than (\<) and greater than (>) characters,
it's [values unit](/values_unit "wikilink").

\- Next configure the name of the parameter.

\- The parameter value is often configured as
[expression](/expression "wikilink") (see first example) but also other
[properties](/property "wikilink") can be configured (see second
example).

\- To finalize the definition of an item, configure a [semicolon
(;)](https://en.wikipedia.org/wiki/Semicolon) character.

## example

`parameter`<periods>` nrPeriods  := 4;`
`parameter`<string>`  RegionName : descr = "Europe";`