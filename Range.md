---
title: Range
permalink: /Range/
---

*[Unit functions](/Unit_functions "wikilink") range*

## syntax

-   range(*valuetype*, *startvalue*, *endvalue*)

## definition

range(*valuetype*, *startvalue*, *endvalue*) **sets the range for a
unit** with [arguments](/argument "wikilink"):

-   *valuetype*, the [value type](/value_type "wikilink") for the
    configured [unit](/unit "wikilink")
-   *startvalue*, the lowest value of the allowed range
-   *endvalue*, the highest value of the allowed range

The range function configures a half open range. This means the value of
[argument](/argument "wikilink"): *startvalue* is the first value that
is part of the range. [Argument](/Argument "wikilink") endvalue is the
first value that falls outside the given range.

## description

The number of entries/elements of a [domain
unit](/domain_unit "wikilink") can be configured with this range
function or with the [NrofRows](/NrofRows "wikilink")
[property](/property "wikilink"). The range function is more flexible
as:

-   It can also be used for two-dimensional [domain
    units](/domain_unit "wikilink"), [grid
    domains](/Grid_Domain "wikilink"), with a [value
    type](/value_type "wikilink") of the pointGroup;
-   all [arguments](/argument "wikilink") can be configured explicitly,
    but can also be the results of calculations.
-   the *startvalue* [argument](/argument "wikilink") can be different
    than the default value of 0.

In earlier [GeoDMS](/GeoDMS "wikilink") version also a range
[property](/property "wikilink") was in use. This
[property](/property "wikilink") was used to specify the range a unit
with two [arguments](/argument "wikilink"), a *startvalue* and
*endvalue*. This [property](/property "wikilink") is nog longer
supported.

## applies to

-   [literal](https://en.wikipedia.org/wiki/Literal_(computer_programming))
    or [parameter](/parameter "wikilink") *valuetype* can be any [value
    type](/value_type "wikilink").
-   [literal](https://en.wikipedia.org/wiki/Literal_(computer_programming))s
    or [parameters](/parameter "wikilink") *startvalue* and *endvalue*
    of the configured *valuetype* [argument](/argument "wikilink")

## since version

5.15

## example

1\. uint32 [domain unit](/domain_unit "wikilink")

[`unit`](/unit "wikilink")<uint32>` Province := `**`range`**`(uint32, 1, 13)`
`{ `
`   `[`attribute`](/attribute "wikilink")`<.> id := id(.); `
`}`

|             |
|-------------|
| Province/id |
| 1           |
| 2           |
| 3           |
| 4           |
| 5           |
| 6           |
| 7           |
| 8           |
| 9           |
| 10          |
| 11          |
| 12          |

*domain Province, nr of rows = 12*
2. spoint [domain unit](/domain_unit "wikilink")

[`unit`](/unit "wikilink")<spoint>` GridDomain := `**`range`**`(spoint, point(10s, 14s), point(15s, 19s))`
`{ `
`   `[`attribute`](/attribute "wikilink")`<.> id := id(.);  `
`}`

|               |
|---------------|
| GridDomain/id |
| (10,14)       |
| (11,14)       |
| (12,14)       |
| (13,14)       |
| (14,14)       |

*GridDomain, nr of rows = 6, nr of cols = 5*