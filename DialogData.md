---
title: DialogData
permalink: /DialogData/
---

Used in combination with the [DialogType](/DialogType "wikilink")
[property](/property "wikilink") to configure information on how to
present [data items](/data_item "wikilink").

If the [DialogType](/DialogType "wikilink") property is configured to
***Map***, the DialogData should refer to the [data
item](/data_item "wikilink") to which the
[Geography](/Geography "wikilink") data is configured ([feature
attribute](/feature_attribute "wikilink")). This is needed to inform the
[GeoDMS](/GeoDMS "wikilink") how to visualise the
[geographic](/Geography "wikilink") domain unit of the requested [data
item](/data_item "wikilink").

The DialogData property can also be configured for a [values
unit](/values_unit "wikilink") describing the [coordinate
system](/How_to_configure_a_coordinate_system "wikilink") used for map
views. In that case the DialogData can be configured with one or
multiple attribute(s) referring to [geographic](/Geography "wikilink")
information. These [attributes](/attribute "wikilink") will then be
grouped into a background layer that is by default presented in each map
view.

If the [feature attribute](/feature_attribute "wikilink") is called
(G)(g)eometry, this property does not have to be configured (since
version 7.206).