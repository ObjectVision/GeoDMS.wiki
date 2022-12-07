---
title: Visualisation Style
permalink: /Visualisation_Style/
---

## introduction

The [GeoDMS GUI](/GeoDMS_GUI "wikilink") contains an interactive map
view component for visualising both [grid data](/grid_data "wikilink")
and [vector data](/vector_data "wikilink") ([points](/point "wikilink"),
[arcs](/arc "wikilink") and [polygon](/polygon "wikilink") features). To
visualise [data items](/data_item "wikilink") in a map view, they must
have a [Geographic](/Geography "wikilink") domain unit.

Various configurable aspects can be used to configure how [data
items](/data_item "wikilink") are visualised:

-   **size/width**: size of [symbols](/point "wikilink") or width of
    [arcs](/arc "wikilink")/[polygon](/polygon "wikilink") outlines
-   **color**: color of [grid](/grid "wikilink") cells,
    [point](/point "wikilink") symbols, [arcs](/arc "wikilink"),
    [polygon](/polygon "wikilink") outlines and the fill color of
    [polygons](/polygon "wikilink").
-   **hedging**: for the interior of [polygons](/polygon "wikilink")
-   **font type**: the font used for the [point](/point "wikilink")
    symbols and labels
-   **font character**: the font character used for the
    [point](/point "wikilink") symbols and labels.

Each aspect has a default style, which can be overruled by configuring
these styles in the configuration. Colors can also be edited with the
[GeoDMS GUI](/GeoDMS_GUI "wikilink").

## configuration of visualisation styles

Visualisation styles are configured for [data
items](/data_item "wikilink") with the
[DialogType](/DialogType "wikilink") property. This
[property](/property "wikilink") indicates which aspect is configured.

For [parameters](/parameter "wikilink") it is advised to configure
visualisation styles values as [expressions](/expression "wikilink")
(than they can be edited with the [expression](/expression "wikilink")
dialog in the [GeoDMS GUI](/GeoDMS_GUI "wikilink")).

Visualisation styles items are configured in two ways:

### As [subitem](/subitem "wikilink") of the [values unit](/values_unit "wikilink") of the item to be visualised

By configuring visualisation styles items as
[subitem](/subitem "wikilink") of the [values
unit](/values_unit "wikilink") of the items to be visualised, these
visualisation styles apply as default style for all [data
items](/data_item "wikilink") with these [values
units](/values_unit "wikilink"). This is a generic way of configuring
visualisation styles.

*Example:*

[`unit`](/unit "wikilink")<string>` vrz_lbl: `[`DialogType`](/DialogType "wikilink")` = "LabelText"`
`{`
`   `[`parameter`](/parameter "wikilink")<float32>` LabelSize := 8[fontsize], `[`DialogType`](/DialogType "wikilink")` = "LabelSize";`
`}`

In this example a [values unit](/values_unit "wikilink") for text labels
is configured with as [subitem](/subitem "wikilink") a
[parameter](/parameter "wikilink") for the fontsize. The
[DialogType](/DialogType "wikilink") for the [values
unit](/values_unit "wikilink") is set to "LabelText" to indicate the
[values unit](/values_unit "wikilink") is used for labels in the map.
The [subitem](/subitem "wikilink") [parameter](/parameter "wikilink")
has a [DialogType](/DialogType "wikilink") = "LabelSize" configured to
inform the [GeoDMS](/GeoDMS "wikilink") that [data
items](/data_item "wikilink") with this [values
unit](/values_unit "wikilink") need to be visualised with a font size of
8 pixels.

The name (LabelSize) of the [subitem](/subitem "wikilink")
[parameter](/parameter "wikilink") has no functional meaning, but for
transparency reasons it is advised to use a clear name like the name of
the [DialogType](/DialogType "wikilink"), see also [naming
conventions](/naming_conventions "wikilink").

The visualisation style item is often a part of a
[Classification](/Classification "wikilink"). This item can be an
[attribute](/attribute "wikilink") with the number of entries of the
class unit, or a [parameter](/parameter "wikilink") with one value for
all classes.

### As [subitem](/subitem "wikilink") of the [data item](/data_item "wikilink") or it's [domain unit](/domain_unit "wikilink") to be visualised

For each [data item](/data_item "wikilink") or it's [domain
unit](/domain_unit "wikilink") visualisation styles can be configured,
overruling an optional visualisation style item configured to it's
[values unit](/values_unit "wikilink").

If a visualisation style is configured as subitem of a
[Geographic](/Geography "wikilink") [domain
unit](/domain_unit "wikilink"), the style will be applied for the all
[data items](/data_item "wikilink") of the same [domain
unit](/domain_unit "wikilink"). Example:

[`attribute`](/attribute "wikilink")<point_rd>` lokatie := point(PresYCoord, PresXCoord, point_rd)`
`{`
`   `[`parameter`](/parameter "wikilink")<uint32>`  SymbolColor := rgb(255,0,0), `[`DialogType`](/DialogType "wikilink")` = "SymbolColor"`
`   `[`parameter`](/parameter "wikilink")<float32>` SymbolSize  := float32(8),      `[`DialogType`](/DialogType "wikilink")` = "SymbolSize";`
`}`

In this example, two [subitems](/subitem "wikilink") are configured to
set the color and size for symbols. In the next paragraphs different
style items are described for [point](/point "wikilink"),
[arc](/arc "wikilink"), [polygon](/polygon "wikilink") layers and for
labels in the map.

For [grid data](/grid_data "wikilink") only the visualisation style for
color, called BrushColor (see also [polygon](/polygon "wikilink") data )
item is relevant.

## styles for

-   [point visualisation](/point_visualisation "wikilink")
-   [arc visualisation](/arc_visualisation "wikilink")
-   [polygon visualisation](/polygon_visualisation "wikilink")
-   [label visualisation](/label_visualisation "wikilink")
-   [scale dependent
    visualisation](/scale_dependent_visualisation "wikilink")
-   [background layer](/background_layer "wikilink")