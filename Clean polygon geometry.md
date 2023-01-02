---
title: Clean polygon geometry
permalink: /Clean_polygon_geometry/
---

Cleaning a [polygon](/polygon "wikilink")
[geometry](/geometry "wikilink") has two purposes:

1\) get rid of unexpected lines in the visualsiation of polygon items in
map views, often due to [coordinate
conversions](/coordinate_conversions "wikilink").

2\) remove double coordinates to finish simplifying your
[geometry](/geometry "wikilink").

Cleaning a [polygon](/polygon "wikilink") geometry can be configured
with the [partitioned union
polygon](/Partitioned_union_polygon_(dissolve_by_attribute) "wikilink")
function, see example:

[`attribute`](/attribute "wikilink")<LatLong_mdegrees>` Geometry_mdegrees_clean (polygon, `[`domain`](/Domain_unit "wikilink")`) := partitioned_union_polygon(Geometry_mdegrees, id(`[`domain`](/Domain_unit "wikilink")`));`