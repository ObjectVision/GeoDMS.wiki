---
title: Case parameter
permalink: /Case_parameter/
---

Each [template](/template "wikilink") has at least one case parameter.

Case parameters are the [arguments](/argument "wikilink") of a
[template](/template "wikilink"). Case parameters are configured as the
first set of [subitems](/subitem "wikilink") of the
[template](/template "wikilink").

Case parameters in the [GeoDMS](/GeoDMS "wikilink") can be any [tree
item](/Tree_item "wikilink") (not only
[parameters](/parameter "wikilink")) They are not explicitly marked in
the [GeoDMS](/GeoDMS "wikilink") syntax. Therefore it is a good habit to
mark the begin and the end of the case parameters with comments, as in
this example.

`Template CombineDistWithANDcond`
`{`
`   `<span style="color:#008800">`// begin case parameters`</span>
`   `[`attribute`](/attribute "wikilink")<meter>` dist1 (bag/vbo);`
`   `[`attribute`](/attribute "wikilink")<meter>` dist2 (bag/vbo);`
`   `<span style="color:#008800">`// end case parameters`</span>

`   `[`attribute`](/attribute "wikilink")<meter>` farest_dist (bag/vbo) := max_elem(dist1, dist1);`
`   `[`container`](/container "wikilink")` aggregations := Aggtemplate(farest_dist);`
`}`

In this example dist1 and dist2 are the case parameters:

To actually use this [template](/template "wikilink") to calculate the
CombineDistWithANDcond, values need to be set for the dist1 and dist2
[attributes](/attribute "wikilink").

With a [case instantiation](/case_instantiation "wikilink"), values are
set for each case variable and the [template](/template "wikilink") is
used in a [expression](/expression "wikilink")

## default values

An [expression](/expression "wikilink") or [primary
data](/Configuration_file "wikilink") can be configured for a case
parameter. The default values are then used if in the [case
instantiation](/case_instantiation "wikilink") no values are set for the
case parameter.

If case parameters are set in the [case
instantiation](/case_instantiation "wikilink"), they will overrule the
default values.