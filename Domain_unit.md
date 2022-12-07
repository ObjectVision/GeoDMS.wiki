---
title: Domain unit
permalink: /Domain_unit/
---

A domain unit defines the
[entity](https://en.wiktionary.org/wiki/entity) to which an
[attribute](/attribute "wikilink") belongs.

Different domain unit types are:

-   [Geographic domain unit](/Geography "wikilink") like: Country, Nuts2
    region, 1km grid cell.
-   Model object like house, service, street. The data is often read
    from an external [storage](/Source "wikilink") (database or file).
-   [Class domain unit](/Classification "wikilink") like Corine, EHS,
    Percentage_10K, often configured as domain unit of a Classification
    Scheme.

The [GeoDMS](/GeoDMS "wikilink") supports both [one-dimensional
(table)](/one-dimensional_domain "wikilink") and [two-dimensional
(grid)](/two-dimensional_domain "wikilink") domains. The [value
type](/value_type "wikilink") of the domain unit defines the number of
dimensions and the [cardinality](/cardinality "wikilink"). The allowed
[value types](/value_type "wikilink") for domain units can be found in
the CanBeDomain column of the [value type](/value_type "wikilink")
table.

## tiled/segmented Data

For tiled/segmented data, a tiled domain unit is needed. A tiled domain
is a domain with an additional tiling/segmenting. Only domains with
[value types](/value_type "wikilink") of more that 2 bytes (all point
value types, uint32, int32, uint64 or int64) can be tiled/segmented.

## configuration

See [domain unit example](/domain_unit_example "wikilink") for how to
configure domain units.