---
title: Grid 2 Point
permalink: /Grid_2_Point/
---

*[Configuration examples](/Configuration_examples "wikilink") Grid 2
Point*

## since version 7.015

Since GeoDMS 7.015 a value function (example) can be used to convert the
[index numbers](/index_numbers "wikilink") of a [grid
domain](/Grid_Domain "wikilink") to world coordinates..

## example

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
` `
**[`attribute`](/attribute "wikilink")<rdc>` ``point_7015_and_later_rel`` ``(griddomain)`` ``:=`` ``id(griddomain)[rdc];`**

A grid [domain](/domain_unit "wikilink") is configured, with rdc as
coordinate [unit](/unit "wikilink"). In the bold line the actual
conversion to world coordinates is configured.