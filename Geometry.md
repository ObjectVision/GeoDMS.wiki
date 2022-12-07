---
title: Geometry
permalink: /Geometry/
---

The [data item](/data_item "wikilink") name: **geometry** is used as
[naming convention](/Naming_conventions "wikilink") for [feature
attributes](/feature_attribute "wikilink") of [vector
data](/vector_data "wikilink").

## origin

In [gdal.vect](/gdal.vect "wikilink"), data is read by default with the
name: geometry.

As [gdal.vect](/gdal.vect "wikilink") is our advised
[StorageManager](/StorageManager "wikilink") for [Vector
data](/Vector_data "wikilink"), we advice to use geometry as name for
primary [feature attributes](/feature_attribute "wikilink") of [vector
data](/vector_data "wikilink").

## DialogType/DialogData

For [vector data](/vector_data "wikilink") domains, the properties
[DialogType](/DialogType "wikilink") en
[DialogData](/DialogData "wikilink") are in use to make the
[GeoDMS](/GeoDMS "wikilink") aware of the [feature
attribute](/feature_attribute "wikilink") for the
[domain](/domain_unit "wikilink").

-   The [DialogType](/DialogType "wikilink") property is configured to
    *"Map"*
-   The [DialogData](/DialogData "wikilink") property is configured to
    the name of the [feature attribute](/feature_attribute "wikilink")

An advantage of naming the [feature
attribute](/feature_attribute "wikilink") geometry is that these
[properties](/property "wikilink") do not have to be configured anymore
in recent versions of the [GeoDMS](/GeoDMS "wikilink"). The [feature
attribute](/feature_attribute "wikilink") than need to be a direct
subitem of the [domain](/domain_unit "wikilink").