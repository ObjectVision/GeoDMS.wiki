---
title: Rjoin
permalink: /Rjoin/
---

*[Relational functions](/Relational_functions "wikilink") rjoin*

## syntax

-   rjoin(*foreign_key*, *primary_key*, *values*)

## definition

rjoin(*foreign_key*, *primary_key*, *values*) results in an
[attribute](/attribute "wikilink") with the **values of
[argument](/argument "wikilink") *values* for the [domain
unit](/domain_unit "wikilink") of [argument](/argument "wikilink")
*foreign_key***.

The resulting [data item](/data_item "wikilink") has the same [values
unit](/values_unit "wikilink") as the *values*
[argument](/argument "wikilink") and the same [domain
unit](/domain_unit "wikilink") as the *foreign_key*
[argument](/argument "wikilink").

## description

The rjoin function is advised if an attribute is available to relate
domain (e.g. a region code), not being a
[relation](/relation "wikilink") in [GeoDMS](/GeoDMS "wikilink") terms.

If a [relation](/relation "wikilink") is available, use the faster
[lookup](/lookup "wikilink") function.

A rjoin function is rewritten to a [rlookup](/rlookup "wikilink")
function (to create a [relation](/relation "wikilink")) and a
[lookup](/lookup "wikilink") function (to use the
[relation](/relation "wikilink")), see the example.

We advise that the *primary_key* [argument](/argument "wikilink") can be
used as [primary key](https://en.wikipedia.org/wiki/Primary_key) for the
[domain unit](/domain_unit "wikilink") of this
[argument](/argument "wikilink"). If multiple instances of this
[argument](/argument "wikilink") occur, the resulting value will be
based on the first [index number](/index_numbers "wikilink") found.

## applies to

-   *foreign_key*: an [attribute](/attribute "wikilink") which can serve
    as [primary key](https://en.wikipedia.org/wiki/Primary_key) for the
    [domain](/domain_unit "wikilink") of the *primary_key*
    [argument](/argument "wikilink"), e.g. a region code.
-   *primary_key*: an [attribute](/attribute "wikilink") which can serve
    as [primary key](https://en.wikipedia.org/wiki/Primary_key) for it's
    own [domain](/domain_unit "wikilink") and with the the same [values
    unit](/values_unit "wikilink") as the *foreign_key*
    [attribute](/attribute "wikilink").
-   *values*: [attribute](/attribute "wikilink") with the requested
    values to be looked up.

## conditions

1.  The [values unit](/values_unit "wikilink") of the
    [arguments](/argument "wikilink") *foreign_key* and *primary_key*
    must match.
2.  The [domain](/domain_unit "wikilink") of
    [arguments](/argument "wikilink") *primary_key* and *values* must
    match.

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<degrees>` rjoinTemperature (City) := `**`rjoin`**`(City/RegionCode, Region/RegionCode, Region/Temperature);`

This is rewritten within the [GeoDMS](/GeoDMS "wikilink") to:

[`attribute`](/attribute "wikilink")<Region>`  Region_rel  (City) := rlookup(City/RegionCode, Region/RegionCode)`
[`attribute`](/attribute "wikilink")<degrees>` Temperature (City) := Region/Temperature[Region_rel];`

|                 |          |                      |
|-----------------|----------|----------------------|
| City/RegionCode |          | **rjoinTemperature** |
| 100             | **12**   |                      |
| 200             | **11**   |                      |
| 300             | **null** |                      |
| 200             | **11**   |                      |
| 400             | **14**   |                      |
| null            | **null** |                      |
| 400             | **14**   |                      |

*domain City, nr of rows = 7*

|                   |                    |
|-------------------|--------------------|
| Region/RegionCode | Region/Temperature |
| 100               | 12                 |
| 200               | 11                 |
| 300               | null               |
| 400               | 14                 |
| 500               | 13                 |

*domain Region, nr of rows = 5*