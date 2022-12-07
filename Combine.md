---
title: Combine
permalink: /Combine/
---

*[Relational functions](/Relational_functions "wikilink") combine*

## syntax

-   combine(*a*, *b*, ... , *n*)

## definition

combine(*a*, *b*, ... , *n*) results in a uint32 [domain
unit](/domain_unit "wikilink") with the
\[<https://en.wikipedia.org/wiki/Cartesian_product>\|**cartesian
product**\] of the [domain units](/domain_unit "wikilink") *a*, *b*,
..., *n*.

The number of elements of the new [domain unit](/domain_unit "wikilink")
is the multiplication of the number of elements of *a*, *b*, ..., *n*.

## description

The combine function generates [subitems](/subitem "wikilink"), named
nr_SequenceNr, in the example *nr_1* for NHDomain and *nr_2* for
YearDomain.

These [data items](/data_item "wikilink") contain
[relations](/relation "wikilink") to the original
[domains](/domain_unit "wikilink") and can be used in a
[lookup](/lookup "wikilink") function to relate
[attributes](/attribute "wikilink") to the new
[domain](/domain_unit "wikilink"), see the example.

Use the [combine_data](/combine_data "wikilink") function to combine
values of [data items](/data_item "wikilink"), resulting in a [data
item](/data_item "wikilink") with the [unit](/unit "wikilink") resulting
from the combine function as [values unit](/values_unit "wikilink").

Use a [combine_uint8_16_32_64](/combine_uint8_16_32_64 "wikilink")
function to configure a [domain unit](/domain_unit "wikilink") for
another [value type](/value_type "wikilink").

## applies to

-   [units](/unit "wikilink") *a*, *b*, ..., *n* with [value
    type](/value_type "wikilink") from group CanBeDomainUnit

## conditions

The combine functions combines a maximum of six [domain
units](/domain_unit "wikilink"). Use a combine in a combine if more
[domain units](/domain_unit "wikilink") need to be combined.

## since version

5.15

## example

`unit`<uint32>` NHCityYear := `**`combine`**`(NHCity, YearDomain)`
`{ `
`   attribute`<string>` NHCity_name := NHCity/name[nr_1];`
`   attribute`<string>` Year        := YearDomain/Year[nr_2];`
`}`

## see also

-   [combine_ uint8_16_32_64](/combine_uint8_16_32_64 "wikilink")
-   [combine_data](/combine_data "wikilink")