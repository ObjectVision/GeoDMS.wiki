---
title: Polygon visualisation
permalink: /Polygon_visualisation/
---

Available [visualisation style](/Visualisation_Style "wikilink")
subitems for [polygon](/polygon "wikilink") data: For the outline of the
polygon the same styles can be configured as for
[arcs](/Arc_visualisation "wikilink").

Available visualisation style [subitems](/subitem "wikilink") for the
interior of the polygon:

[`parameter`](/parameter "wikilink")<uint32>` BrushColor := rgb(255,0,0), `[`DialogType`](/DialogType "wikilink")` = "BrushColor";`
[`parameter`](/parameter "wikilink")<int16>`  HatchStyle := 0s          , `[`DialogType`](/DialogType "wikilink")` = "HatchStyle";`

## description

-   **BrushColor**: a [data item](/data_item "wikilink") with [value
    type](/value_type "wikilink") uint32 and as
    [expression](/expression "wikilink") a (set) of rgb values.
    Configure BrushColor := 4294967295 for a transparant brushcolor (the
    value represents the nulll value for this [value
    type](/value_type "wikilink"). The BrushColor
    [attribute](/attribute "wikilink") is also in use for [grid
    data](/grid_data "wikilink").
-   **HatchStyle**: a [data item](/data_item "wikilink") with [value
    type](/value_type "wikilink") int16 and as
    [expression](/expression "wikilink") values between 0 and 6,
    indicating the hatching style. The following examples show the
    different hatching styles:

[link=Special:FilePath/Poly_visualisation.png](/File:Poly_visualisation.png "wikilink")