---
title: Point()
permalink: /Point()/
---

*[Geometric functions](/Geometric_functions "wikilink") point*

## syntax

-   point(*column*, *row*, *pointunit*)

## definition

point(*column*, *row*, *pointunit*) results in a two-dimensional
**[point](/point "wikilink") [data item](/data_item "wikilink")**.

The coordinates are derived from the one-dimensional *column* and *row*
[data items](/data_item "wikilink").

The third [argument](/argument "wikilink") is the resulting point
[values unit](/values_unit "wikilink").

## description

The default order of column, row can be overruled in the config.ini with
the rule:

*ConfigPointColRow=1*

If this setting is configured, the order in all point functions of the
configuration becomes row, column. This row, column order is more common
in graphs and geographic coordinate systems.

## applies to

-   *column* and *row* [data items](/data_item "wikilink") with
    (u)int16, (u)int32, float32 or float64 [value
    type](/value_type "wikilink")
-   *pointunit* with wpoint, spoint, upoint, ipoint, fpoint or dpoint
    [value type](/value_type "wikilink")

## conditions

1.  The [value type](/value_type "wikilink") of the *column* and *row*
    [data items](/data_item "wikilink") must match with each other and
    with the pointunit:
    -   uint16 [data items](/data_item "wikilink") for wpoint
        [units](/unit "wikilink");
    -   int16 [data items](/data_item "wikilink") for spoint
        [units](/unit "wikilink");
    -   uint32 [data items](/data_item "wikilink") for upoint
        [units](/unit "wikilink");
    -   int32 [data items](/data_item "wikilink") for ipoint
        [units](/unit "wikilink");
    -   float32 [data items](/data_item "wikilink") for fpoint
        [units](/unit "wikilink");
    -   float64 [data items](/data_item "wikilink") for dpoint
        [units](/unit "wikilink").
2.  The [domain units](/domain_unit "wikilink") of the *column*, *row*
    and resulting [data items](/data_item "wikilink") must match.

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<fpoint>` pointXY (ADomain) := `**`point`**`(`*`Ycoord`*`, `*`Xcoord`*`, `*`fpoint`*`);`

|        |        |                      |             |
|--------|--------|----------------------|-------------|
| Ycoord | Xcoord |                      | **pointXY** |
| 401331 | 115135 | **{401331, 115135}** |             |
| 399476 | 111803 | **{399476, 111803}** |             |
| 399289 | 114903 | **{399289, 114903}** |             |
| 401729 | 111353 | **{401729, 111353}** |             |
| 398696 | 111741 | **{398696, 111741}** |             |

*ADomain, nr of rows = 5*