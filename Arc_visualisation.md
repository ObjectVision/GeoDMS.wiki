---
title: Arc visualisation
permalink: /Arc_visualisation/
---

Available [visualisation style](/Visualisation_Style "wikilink")
[subitems](/subitem "wikilink") for [arc](/arc "wikilink") data:

[`parameter`](/parameter "wikilink")<uint32>` PenColor      := rgb(255,0,0), DialogType = "`**`PenColor`**`";`
[`parameter`](/parameter "wikilink")<int16>`  PenWidth      := 2s          , DialogType = "`**`PenWidth`**`";`
[`parameter`](/parameter "wikilink")<meter>`  PenWorldWidth := 5[meter]    , DialogType = "`**`PenWorldWidth`**`";`
[`parameter`](/parameter "wikilink")<int16>`  PenStyle      := 0s          , DialogType = "`**`PenStyle`**`";`

## description

-   **PenColor**: a data item with [value type](/value_type "wikilink")
    uint32 and as [expression](/expression "wikilink") a (set) of rgb
    values.
-   **PenWidth**: a data item with [value type](/value_type "wikilink")
    int16 and as [expression](/expression "wikilink") a (set) of values
    indicating the width of the arc.
-   **PenWorldWidth**: a data item with the same [values
    unit](/values_unit "wikilink") as the [values
    unit](/values_unit "wikilink") of the unit for the
    [coordinate](/How_to_configure_a_coordinate_system "wikilink")
    system. The PenWorldWidth specifies a size in e.g. meters, which is
    dependent on the zoom level in the map view. With this property a
    zoom dependent width can be configured.
-   **PenStyle**: a data item with [value type](/value_type "wikilink")
    int16 and as [expression](/expression "wikilink") values between 0
    and 5, indicating the line style. The following examples show the
    different penstyles:

[<File:Arc> visualisation.png](/File:Arc_visualisation.png "wikilink")

Style 5 does not show the [arc](/arc "wikilink") at all (which can be
useful in a classification scheme where some arcs need to be hidden).