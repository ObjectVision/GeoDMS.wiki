---
title: Union unit
permalink: /Union_unit/
---

*[Relational functions](/Relational_functions "wikilink") union_unit*

## syntax

-   union_unit(*a*, *b*, ... , *n*)

## definition

union_unit(*a*, *b*, ... , *n*) results in a uint32 [domain
unit](/domain_unit "wikilink"), based on the [domain
units](/domain_unit "wikilink"): *a*, *b*, .., *n*.

The number of elements of the new [domain](/domain_unit "wikilink") is
the **sum of the number of elements** of the [domain
units](/domain_unit "wikilink"): *a*, *b*, .., *n*.

## description

Use the [union_data](/union_data "wikilink") function to union [data
items](/data_item "wikilink") for new [domain
units](/domain_unit "wikilink").

The union_unit function results in a uint32 [domain
unit](/domain_unit "wikilink"). Use a union_unit_uint8_16_32_64 function
to configure a [domain](/domain_unit "wikilink") of another [value
type](/value_type "wikilink").

## applies to

Units *a*, *b*, .., *n* with [value types](/value_type "wikilink") from
the group CanBeDomainUnit

## since version

5.15

## example

[`unit`](/unit "wikilink")<uint32>` HollandCity := `**`union_unit`**`(NHCity, ZHCity);  Result = domain unit with 8 rows`

[`unit`](/unit "wikilink")<uint32>` NHCity: nrofrows = 3; `
[`unit`](/unit "wikilink")<uint32>` ZHCity: nrofrows = 5;`

## see also

-   [union_unit_uint8_16_32_64](/union_unit_uint8_16_32_64 "wikilink")
-   [union_data](/union_data "wikilink")