---
title: Point visualisation
permalink: /Point_visualisation/
---

## available [visualisation style](/Visualisation_Style "wikilink") [subitems](/subitem "wikilink") for [point](/point "wikilink") data

[`parameter`](/parameter "wikilink")<uint32>`  SymbolColor      := rgb(255,0,0)  ,  `[`DialogType`](/DialogType "wikilink")` = "`**`SymbolColor`**`";`
[`parameter`](/parameter "wikilink")<float32>` SymbolSize       := 8f            ,  `[`DialogType`](/DialogType "wikilink")` = "`**`SymbolSize`**`";`
[`parameter`](/parameter "wikilink")`<meter>   SymbolWorldSize  := 10[meter]     ,  `[`DialogType`](/DialogType "wikilink")` = "`**`SymbolWorldSize`**`";`
[`parameter`](/parameter "wikilink")<string>`  SymbolFont       := 'GeoDMS Font' ,  `[`DialogType`](/DialogType "wikilink")` = "`**`SymbolFont`**`";`
[`parameter`](/parameter "wikilink")<int16>`   SymbolIndex      := 35s           ,  `[`DialogType`](/DialogType "wikilink")` = "`**`SymbolIndex`**`";`

Description:

-   **SymbolColor**: a [data item](/data_item "wikilink") with [value
    type](/value_type "wikilink") uint32 and as
    [expression](/expression "wikilink") a (set) of rgb values.
-   **SymbolSize**: a [data item](/data_item "wikilink") with [value
    type](/value_type "wikilink") float32 and as
    [expression](/expression "wikilink") a (set) of values indicating
    the symbol character size in pixels.
-   **SymbolWorldSize**: a [data item](/data_item "wikilink") with the
    same [values unit](/values_unit "wikilink") as the [values
    unit](/values_unit "wikilink") of the unit for the [coordinate
    system](/How_to_configure_a_coordinate_system "wikilink"). The
    SymbolWorldSize specifies a size in e.g. meters, which is dependent
    on the zoom level in the map view. With this
    [property](/property "wikilink") a zoom dependent size can be
    configured.
-   **SymbolFont**: a [data item](/data_item "wikilink") with [value
    type](/value_type "wikilink") string and as
    [expression](/expression "wikilink") the font to be used. The
    [GeoDMS](/GeoDMS "wikilink") Font, named in the example, is a font
    that is installed with a [GeoDMS](/GeoDMS "wikilink") application.
    It contains different symbols to be used for
    [point](/point "wikilink") data in the map view. See your Windows
    Reference for more information on how to use fonts. The
    [GeoDMS](/GeoDMS "wikilink") font is the default value for this
    visualisation style.
-   **SymbolIndex**: a [data item](/data_item "wikilink") with [value
    type](/value_type "wikilink") int16 and an
    [expression](/expression "wikilink") that indicates the character
    symbol in the font.