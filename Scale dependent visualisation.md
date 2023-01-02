---
title: Scale dependent visualisation
permalink: /Scale_dependent_visualisation/
---

Layers in the map view can be made
[visible](/Visualisation_Style "wikilink") within a defined scale range.
Detailed information can be shown if the user zooms in to a small area
and more overview information if the user is zoomed out to a large area.

The MinPixSize and MaxPixSize [subitem](/subitem "wikilink")
[parameters](/parameter "wikilink") for the [domain
unit](/domain_unit "wikilink") of the layer can be used for scale
dependent visualisation.

*Example:*

[`unit`](/unit "wikilink")<uint32>` house`
`:   `[`StorageName`](/StorageName "wikilink")` = "%SourceDataDir%/house.csv"`
`,   `[`StorageType`](/StorageType "wikilink")` = "gdal.vect" `
`{`
`   `[`parameter`](/parameter "wikilink")<float32>` ZoomInLimit  :=   0.00025f, DialogType = "`***`MinPixSize`***`";`
`   `[`parameter`](/parameter "wikilink")<float32>` ZoomOutLimit := 200.0f    , DialogType = "`***`MaxPixSize`***`";`
`}`

The ZoomInLimit [parameter](/parameter "wikilink") (The name of the
[subitem](/subitem "wikilink") [parameters](/parameter "wikilink") have
no functional meaning, but for transparency reasons it is advised to use
clear names) with the property [DialogType](/DialogType "wikilink")
configured to "MinPixSize", configures the lower limit of the zoom range
for all [data items](/data_item "wikilink") with house as [domain
unit](/domain_unit "wikilink").The ZoomOutLimit with the property
[DialogType](/DialogType "wikilink") configured to "MaxPixSize"
configures the upper limit.

The values for these limits are configured as
[expressions](/expression "wikilink") in the
[metric](/metric "wikilink") of the coordinate system used, in the
example meters. The configured [parameters](/parameter "wikilink") in
the example define that this layer will be visualised if the zoom level
is more than 0.00025 meter and less than 200.0 meter for one pixel.