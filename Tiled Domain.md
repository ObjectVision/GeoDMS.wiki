---
title: Tiled Domain
permalink: /Tiled_Domain/
---

A tiled domain is a [domain](/domain_unit "wikilink") with a additional
[tiling](https://en.wikipedia.org/wiki/Tiled_rendering).

For one-dimensional [domain units](/domain_unit "wikilink") the word
segmented is the synonym for tiled [domain](/domain_unit "wikilink")

A tiled domain can be configured with the
[TiledUnit](/TiledUnit "wikilink") function.

[Domain units](/domain_unit "wikilink") with [value
types](/value_type "wikilink") of more that **2** bytes can be tiled,
so:

-   all Points Type [value types](/value_type "wikilink"):
    [spoint](/spoint "wikilink"), [ipoint](/ipoint "wikilink"),
    [wpoint](/wpoint "wikilink"), [upoint](/upoint "wikilink").
-   [uint32](/uint32 "wikilink")
-   [int32](/int32 "wikilink")
-   [uint64](/uint64 "wikilink")
-   [int64](/int64 "wikilink")

thus not (u)[int16](/int16 "wikilink"), (u)[int8](/int8 "wikilink"), nor
[uint4](/uint4 "wikilink"), [uint2](/uint2 "wikilink") or
[bool](/bool "wikilink")) can be tiled.

## tiles as a set of Ranges

Each [domain unit](/domain_unit "wikilink") has a range of valid values,
determined by the inclusive Lower Bound and exclusive Upper Bound.

For Point [value types](/value_type "wikilink") this result in a
rectangular box of valid values.