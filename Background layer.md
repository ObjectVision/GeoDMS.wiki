---
title: Background layer
permalink: /Background_layer/
---

One or a set of [data items](/data_item "wikilink") can be configured as
background layer. A background layer is automatically presented in each
new map view.

The background layer usually consists of a (set of) reference layers,
they can be scale dependent. In the legend of the map view they are
combined to one entry called Background.

The background layerset is configured with the
[DialogData](/DialogData "wikilink") property for the [unit for the
coordinate system](/How_to_configure_a_coordinate_system "wikilink").

*Example:*

[`unit`](/unit "wikilink")<fpoint>` point_rd := baseunit('m', fpoint),  `[`DialogData`](/DialogData "wikilink")` = "SourceData/reference/level_III/Amsterdam/map_bw;SourceData/reference/level_III/Utrecht/map_bw;"`

In the example two [data items](/data_item "wikilink") are configured as
Background Layer, of which ten are scale dependent. A semicolon(;)
character is used as delimiter between the item names.

## WMS

Since version 7.163 the [GeoDMS](/GeoDMS "wikilink") supports web
mapping services ([WMS](https://en.wikipedia.org/wiki/Web_Map_Service))
as an alternative background layer. See [WMS background
layer](/WMS_background_layer "wikilink") for examples on how to
configure such a WMS webservice.