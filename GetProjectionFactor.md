---
title: GetProjectionFactor
permalink: /GetProjectionFactor/
---

*[Unit functions](/Unit_functions "wikilink") GetProjectionFactor*

## syntax

-   *GetProjectionFactor(*gridunit*)*

## definition

GetProjectionFactor(*gridunit*) results in a
[parameter](/parameter "wikilink") with a dpoint [value
type](/value_type "wikilink"), indicating the gridsize in both X and Y
directions.

The grid size is expressed in the [unit](/unit "wikilink") of the
[coordinate system](/Grid_Domain "wikilink")'''.

## description

The GetProjectionFactor function in combination with the
[GetProjectionFactor](/GetProjectionFactor "wikilink") function was used
to calculate [grid](/grid "wikilink") [relations](/relation "wikilink")
for a set of points.

Since GeoDMS version 7.015 this is done with the
[value](/value "wikilink") function, see [Configuration
examples](/Configuration_examples "wikilink") Grid

## applies to

-   [unit](/unit "wikilink") *gridunit* with Point [value
    type](/value_type "wikilink") of the group CanBeDomainUnit

## since version

5.44

## example

[`unit`](/unit "wikilink")<fpoint>` rdc_meter: range = "[{300000, 0}, {625000, 280000})"; `
[`unit`](/unit "wikilink")<spoint>` rdc_100 := `
`   range(`
`      gridset(`
`          rdc_meter`
`         ,point(     -100f,     100f), rdc_meter)`
`         ,point(625000f, 10000f), rdc_meter)`
`         ,'spoint'`
`      ), point(0s,0s), point((3250s, 2700s)`
`   );`

[`unit`](/unit "wikilink")<fpoint>` projBase := `**`GetProjectionFactor`**`(rdc_100);`

*result: projFactor = \[(-100.0, 100.0)\]*.

## see also

-   [GetProjectionBase](/GetProjectionBase "wikilink")
-   [GetProjectionOffset](/GetProjectionOffset "wikilink")