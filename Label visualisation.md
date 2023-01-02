---
title: Label visualisation
permalink: /Label_visualisation/
---

[Visualisation styles](/Visualisation_Style "wikilink") for labels For
[point](/point "wikilink") and [polygon](/polygon "wikilink") data,
labels can be visualised in the map view. Available visualisation style
[subitems](/subitem "wikilink") for labels:

[`parameter`](/parameter "wikilink")<string>`  LabelText      := 'Netherlands'   , `[`DialogType`](/DialogType "wikilink")` = "`**`LabelText`**`";`
[`parameter`](/parameter "wikilink")<uint32>`  LabelColor     := rgb(255,0,0)    , `[`DialogType`](/DialogType "wikilink")` = "`**`LabelColor`**`";`
[`parameter`](/parameter "wikilink")<uint32>`  LabelBackColor := rgb(255,255,0)  , `[`DialogType`](/DialogType "wikilink")` = "`**`LabelBackColor`**`";`
[`parameter`](/parameter "wikilink")<float32>` LabelSize      := 8f              , `[`DialogType`](/DialogType "wikilink")` = "`**`LabelSize`**`"   `
[`parameter`](/parameter "wikilink")<meter>`   LabelWorldSize := 10[meter]       , `[`DialogType`](/DialogType "wikilink")` = "`**`LabelWorldSize`**`";`
[`parameter`](/parameter "wikilink")<string>`  LabelFont      := 'Arial'         , `[`DialogType`](/DialogType "wikilink")` = "`**`LabelFont`**`";`

## description

-   **LabelText**: a [data item](/data_item "wikilink") with [value
    type](/value_type "wikilink") string and as
    [expression](/expression "wikilink") the labels to be visualised.
-   **LabelColor**: a [data item](/data_item "wikilink") with [value
    type](/value_type "wikilink") uint32 and as
    [expression](/expression "wikilink") a (set) of rgb values, used to
    configure the color of the text.
-   **LabelBackColor**: a [data item](/data_item "wikilink") with [value
    type](/value_type "wikilink") uint32 and as
    [expression](/expression "wikilink") a (set) of rgb values, used to
    configure to background frame color around the text.
-   **LabelSize**: a [data item](/data_item "wikilink") with [value
    type](/value_type "wikilink") float32 and as
    [expression](/expression "wikilink") a (set) of values indicating
    the fontsize in pixels
-   **LabelWorldSize**: a [data item](/data_item "wikilink") with the
    same [values unit](/values_unit "wikilink") as the [values
    unit](/values_unit "wikilink") of the base unit for the [coordinate
    system](/How_to_configure_a_coordinate_system "wikilink"). The
    LabelWorldSize specifies a size in e.g. meters, which is dependent
    on the zoom level in the map view. With this
    [property](/property "wikilink") a zoom dependent size can be
    configured.
-   **LabelFont**: a [data item](/data_item "wikilink") with [value
    type](/value_type "wikilink") string and as
    [expression](/expression "wikilink") the font to be used.