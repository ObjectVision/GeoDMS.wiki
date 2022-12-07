---
title: TiledUnit
permalink: /TiledUnit/
---

*[Unit functions](/Unit_functions "wikilink") TiledUnit*

## syntax

-   TiledUnit(*tilesize*)

## definition

The TiledUnit function results in a **[segmented/tiled domain
unit](/Tiled_Domain "wikilink")**, the *tilesize*
[argument](/argument "wikilink") defines the size of each tile.

The [values unit](/values_unit "wikilink") of the "tilesize"
[argument](/argument "wikilink") must be the original [domain
unit](/domain_unit "wikilink") from which the tiled unit is made.

TiledUnits are often used for [grid domains](/Grid_Domain "wikilink").
The *tilesize* argument for these two-dimensional domain is also
two-dimensional (Point [value type](/value_type "wikilink")).

For one-dimensional (tables) [domains](/domain_unit "wikilink"), the
*tilesize* argument is one-dimensional. For these domains the concept
segmented domain is also used as synonym of [tiled
domain](/Tiled_Domain "wikilink").

## description

[Tiled units](/Tiled_Domain "wikilink") are useful if the original
[domain unit](/domain_unit "wikilink") has a very large number of items
(think for example of a grid unit of 100 meter cells for the whole of
Europe).

Calculating with data items might cause memory problems (in a win32
environment). Tiling the original units can solve these problems.

If a tiled unit is configured as [domain unit](/domain_unit "wikilink"),
calculations are processed on each tile separately.

The results are presented to the user in the same manner as untiled
domains.

## applies to

-   [parameter](/parameter "wikilink") or
    [literal](https://en.wikipedia.org/wiki/Literal_(computer_programming))
    *tilesize*

## conditions

-   the [values unit](/values_unit "wikilink") of the *tilesize*
    argument must match be the original [domain
    unit](/domain_unit "wikilink"), from which the [tiled
    unit](/Tiled_Domain "wikilink") is derived

## since version

6.024

## example

1: uint32 domain unit

[`unit`](/unit "wikilink")<uint32>` building_untiled: nrofrows = 100000000`
[`unit`](/unit "wikilink")<uint32>` building := `**`TiledUnit`**`(25000[building)`
`{`
`      attribute`<float32>` a_attribute := building_untiled/a_attribute [id(.)[building_untiled]];`
`}`

*result: a tiled/segmented domain of buildings, with tiles of 25000
entries each.*

2: spoint (grid) domain

[`unit`](/unit "wikilink")<spoint>` gridunit_untiled := range(gridset(`
`         point/Source/point_rd`
`        ,point(-1f    , 1f     , point/Source/point_rd)`
`        ,point(405600f, 111300f, point/Source/point_rd)`
`        ,spoint"`
`     ),point(  0s  , 0s), point(500s, 400s)`
`  );`

[`unit`](/unit "wikilink")<spoint>` gridunit := `**`TiledUnit`**`(point(100s, 200s, gridunit_untiled));`

*result: a tiled grid unit, called TiledUnit with 10 tiles of 100 \* 200
cells each.*