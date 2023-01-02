---
title: How to configure a coordinate system
permalink: /How_to_configure_a_coordinate_system/
---

[Geographic](/Geography "wikilink") [coordinate
systems](/coordinate_system "wikilink") are configured with a set of
related [units](/unit "wikilink").

The following example shows how to configure the Dutch coordinate system
([Rijksdriehoekmeting](https://nl.wikipedia.org/wiki/Rijksdriehoekscoördinaten))
:

[`unit`](/unit "wikilink")<float32>` m := baseunit('m', float32);`
[`unit`](/unit "wikilink")<fpoint>` point_rd_base`
`:  DialogData = "ngr_layer" `
`,  Format     = "`[`EPSG:28992`](https://en.wikipedia.org/wiki/EPSG_Geodetic_Parameter_Dataset)`";`

[`unit`](/unit "wikilink")<fpoint>` point_rd := range(point_rd_base, point(300000[m],0[m]), point(625000[m],280000[m]));`

Three [unit](/unit "wikilink")s are configured:

1.  m: a [baseunit](/BaseUnit "wikilink") for items with as
    [metric](/metric "wikilink"): meter. The coordinate in the
    ([Rijksdriehoekmeting](https://nl.wikipedia.org/wiki/Rijksdriehoekscoördinaten))
    are expressed in meters.
2.  point_rd_base: the coordinate sytem base [unit](/unit "wikilink").
    The format property for this unit refers to
    [EPSG:28992](https://en.wikipedia.org/wiki/EPSG_Geodetic_Parameter_Dataset),
    the [EPSG
    code](https://en.wikipedia.org/wiki/EPSG_Geodetic_Parameter_Dataset)
    for the
    [Rijksdriehoekmeting](https://nl.wikipedia.org/wiki/Rijksdriehoekscoördinaten).
    This format property is only in use for descriptive purposes. The
    DialogData property for this [unit](/unit "wikilink") refers to the
    background layer, in the case a [WMS
    layer](/WMS_background_layer "wikilink").
3.  point_rd: the coordinate system [unit](/unit "wikilink") is
    configured with an [expression](/expression "wikilink"), defining
    the range of allowed values. The first argument of this
    [range](/range "wikilink") function refers to the coordinate system
    base unit, relating the set of allowed values to the coordinate
    system used, in this case
    [Rijksdriehoekmeting](https://nl.wikipedia.org/wiki/Rijksdriehoekscoördinaten).

If coordinate systems are configured in this way, [Vector
data](/vector_data "wikilink") with point_rd as [values
unit](/values_unit "wikilink") for it's feature attributes and
[Grid](/Grid "wikilink") data relating to point_rd can be combined in
the same map view. The [GeoDMS](/GeoDMS "wikilink") supports
[functions](/Operators_and_functions "wikilink") for coordinate
conversions, especially from and to coordinates in the
([Rijksdriehoekmeting](https://nl.wikipedia.org/wiki/Rijksdriehoekscoördinaten)).
See operator group [Point](/Point "wikilink") for these
[functions](/Operators_and_functions "wikilink").