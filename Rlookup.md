---
title: Rlookup
permalink: /Rlookup/
---

*[Relational functions](/Relational_functions "wikilink") rlookup*

## syntax

-   rlookup(*foreign_key*, *primary_key*)

## definition

rlookup(*foreign_key*, *primary_key*) results in a
**[relation](/relation "wikilink") from the
[domain](/domain_unit "wikilink") of the *foreign_key*
[argument](/argument "wikilink") towards the
[domain](/domain_unit "wikilink") of the *primary key*
[argument](/argument "wikilink")** .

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

## description

We advise that the second [argument](/argument "wikilink") can be used
as [primary key](https://en.wikipedia.org/wiki/Primary_key) for the
[domain unit](/domain_unit "wikilink") of this
[argument](/argument "wikilink").

If multiple instances of the second argument occur, the resulting value
will be the first [index number](/index_numbers "wikilink") found.

## applies to

-   [attributes](/attribute "wikilink") *foreign_key* and *primary_key*
    with Numeric, Point, uint2, unit4, bool or string [value
    type](/value_type "wikilink")

## conditions

The [values unit](/values_unit "wikilink") of the
[arguments](/argument "wikilink") *foreign_key* and *primary_key* must
match.

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<Region>` Region_rel (City) := `**`rlookup`**`(City/RegionCode, Region/RegionCode);`

|                 |          |                |
|-----------------|----------|----------------|
| City/RegionCode |          | **Region_rel** |
| 100             | **0**    |                |
| 200             | **1**    |                |
| 300             | **2**    |                |
| 200             | **1**    |                |
| 400             | **3**    |                |
| null            | **null** |                |
| 400             | **3**    |                |

*domain City, nr of rows = 7*

|                   |
|-------------------|
| Region/RegionCode |
| 100               |
| 200               |
| 300               |
| 400               |
| 500               |

*domain Region, nr of rows = 5*