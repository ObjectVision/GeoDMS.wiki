---
title: Gridset
permalink: /Gridset/
---

*[Unit functions](/Unit_functions "wikilink") gridset*

## syntax

-   gridset(*coordinate_unit*, *size*, *offset*, *valuetype*)

## definition

gridset(*coordinate_unit*, *size*, *offset*, *valuetype*) configures a
[grid domain](/Grid_Domain "wikilink") with a
[projection](/projection "wikilink") to a
\[\[/wikipedia:Geographic_coordinate_system\|coordinate system (e.g. Lat
long or RD \[EPSG:28992\])\]\].

The gridset function has the following arguments:

-   the *baseunit* in which the [coordinates of the coordinate
    system](/How_to_configure_a_coordinate_system "wikilink") are
    expressed;
-   the *size* of the grid cells in both X and Y directions, expressed
    in the [base unit](/BaseUnit "wikilink");
-   the *offset*, the coordinates of the top left coordinate, expressed
    in the [base unit](/BaseUnit "wikilink");
-   the *[value type](/value_type "wikilink")* of the resulting [domain
    unit](/domain_unit "wikilink") (in earlier versions the [value
    type](/value_type "wikilink") was configured as string, this is not
    supported anymore).

## applies to

-   [unit](/unit "wikilink") *baseunit* with a Point [value
    type](/value_type "wikilink")
-   [parameter](/parameter "wikilink") or literal *size* is with a Point
    [value type](/value_type "wikilink")
-   [parameter](/parameter "wikilink") or literal *offset* is with a
    Point [value type](/value_type "wikilink")
-   *valuetype* with a Point [value type](/value_type "wikilink") of the
    group CanBeDomainUnit

## conditions

The [values unit](/values_unit "wikilink") of the *baseunit*, *size* and
*offset* [arguments](/argument "wikilink") must match.

## since version

5.15

## example

[`unit`](/unit "wikilink")<fpoint>` rdc_m := range(fpoint, point(300000f,0f), point(625000f,280000f))`
`,  label = "rijksdriehoekmeting in meters";`

[`unit`](/unit "wikilink")<spoint>` rdc_100 := range(`
`      `**`gridset`**`(`
`          rdc_m`
`         ,point(     -100f,     100f, rdc_m)`
`         ,point(625000f, 10000f, rdc_m)`
`         ,spoint`
`      )`
`      ,point(      0s,       0s)`
`      ,point(3250s, 2700s)`
`   );`