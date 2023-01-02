---
title: Point 2 Grid
permalink: /Point_2_Grid/
---

*[Configuration examples](/Configuration_examples "wikilink") Point 2
Grid*

## since version 7.015

Since GeoDMS 7.015 a [relation](/relation "wikilink") to a [grid
domain](/Grid_Domain "wikilink") can be configured easily with the value
function (example), based on a point [attribute](/attribute "wikilink")
of a vector [domain](/domain_unit "wikilink").

The resulting [attribute](/attribute "wikilink") will contain the [index
numbers](/index_numbers "wikilink") of the related [grid
domain](/Grid_Domain "wikilink") for the vector
[domain](/domain_unit "wikilink").

### example

<span style="color:#008800">`// coordinate system `</span>
[`unit`](/unit "wikilink")<fpoint>` rdc_base : format = "EPSG:28992",`
[`unit`](/unit "wikilink")<fpoint>` rdc      := range(rdc_base, point(300000f,0f), point(625000f,280000f));`
` `
<span style="color:#008800">`// configuration of grid domain, related to the rdc`</span>
[`unit`](/unit "wikilink")<spoint>` griddomain := range(`
`      gridset(rdc, point(-100f, 100f, rdc), point(625000f, 10000f, rdc) ,'spoint')`
`     ,point(   0s,    0s)`
`     ,point(3250s, 2700s)`
`  );`

<span style="color:#008800">`// configuration of vector domain, with a point attribute in rdc coordinates`</span>
[`unit`](/unit "wikilink")<uint32>` vectordomain: nrofrows = 4`
`{`
`   `[`attribute`](/attribute "wikilink")<rdc>` point: [{20427,69272},{17502,95885},{3188,80531},{12620,112190}];`
`}`

**[`attribute`](/attribute "wikilink")<griddomain>` ``grid_7015_and_later_rel`` ``(vectordomain)`` ``:=`` ``vectordomain/point[griddomain];`**

A grid and vector [domain](/domain_unit "wikilink") are configured, both
with rdc as coordinate [unit](/unit "wikilink"). In the bold line the
actual [relation](/relation "wikilink") is configured. The
[value](/value "wikilink") functions works as the coordinates used are
expressed in the same coordinates (in this case rdc).

The [value](/value "wikilink") function can also be applied to calculate
coordinate transformations, if the format strings of the coordinate
systems are known. These strings need to be configured in the format
[property](/property "wikilink") of these base units for the [coordinate
systems](/How_to_configure_a_coordinate_system "wikilink").

## before version 7.015

Before [GeoDMS](/GeoDMS "wikilink") version 7.015 such a
[relation](/relation "wikilink") needed to be configured with the
[GetProjectionFactor](/GetProjectionFactor "wikilink") and
[GetProjectionOffset](/GetProjectionOffset "wikilink") functions to
relate a point [attribute](/attribute "wikilink") in world coordinates
to a [grid domain](/Grid_Domain "wikilink").

### example

<span style="color:#008800">`// coordinate system, grid and vector domain are similar `</span>
[`parameter`](/parameter "wikilink")<rdc>` projOffset := GetProjectionOffset (griddomain); `<span style="color:#008800">`// Result: [{625000, 10000)]`</span>
[`parameter`](/parameter "wikilink")<rdc>` projFactor := GetProjectionFactor (griddomain); `<span style="color:#008800">`// Result: [(-100.0, 100.0)]`</span>

**[`attribute`](/attribute "wikilink")<griddomain>` ``grid_before_7015_rel`` ``(vectordomain)`` ``:=`` ``value((vectordomain/point`` ``-`` ``projOffset)`` ``/`` ``projFactor,`` ``griddomain);`**

In the bold line the actual [relation](/relation "wikilink") is
configured. The projOffset and projFactor are used to relate the points
in the rdc coordinates to the griddomain.

## backward incompability

To make your configuration working both in versions before and after
7.015, you need to configure an expression in which the
[GeoDMSVersion](/GeoDMSVersion "wikilink") function is used to determine
the running [GeoDMS](/GeoDMS "wikilink") version.

### example

[`attribute`](/attribute "wikilink")<griddomain>` grid_rel (vectordomain) := = GeoDMSVersion() > 7.015`
`   ? 'vectordomain/point[rdc]'`
`   : 'value((vectordomain/point - projOffset) / projFactor, griddomain")';`

The [expression](/expression "wikilink") in the example with the double
== is an [indirect expression](/Indirect_expressions "wikilink"). Based
on the [GeoDMSVersion](/GeoDMSVersion "wikilink") the grid_rel is
calculated in a different way.