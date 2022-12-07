---
title: DialogType
permalink: /DialogType/
---

Together with the [DialogData](/DialogData "wikilink") property, this
property defines how data is visualised. The following options are
available:

-   ***Classification***: Defines a ClassBreaks item of a classification
    scheme. Configure this option for ClassBreaks items, to inform the
    [GeoDMS](/GeoDMS "wikilink") the attribute is used for class
    boundaries of classifications and can be viewed/modified with the
    Classification and Palette editor in the
    [GeoDMS](/GeoDMS "wikilink") GUI. See ClassBreaks item in a
    classification scheme for more information on ClassBreaks items.
-   ***Palette***: Defines a palette item of a classification scheme.
    Configure this option for palette items, to inform the
    [GeoDMS](/GeoDMS "wikilink") the attribute is used for the
    definition of colors in classifications and can be viewed/modified
    with the (Classification and) Palette editor in the
    [GeoDMS](/GeoDMS "wikilink") GUI. See Visualisation style items in a
    classification scheme for more information on palette items.
-   ***Labels***: Defines a labels item of a classification scheme.
    Configure this option for labels items, to inform the
    [GeoDMS](/GeoDMS "wikilink") the attribute is used for the labels in
    classifications and can be viewed/modified with the (Classification
    and) Palette editor in the [GeoDMS](/GeoDMS "wikilink") GUI. See
    Labels item in a classification scheme for more information on
    labels items.
-   ***Map***: This option is configured for domain units, to inform the
    [GeoDMS](/GeoDMS "wikilink") that all data items with this domain
    unit can be visualised in a map view. The DialogData property should
    refer to the attribute with the geographical data configured. If the
    [feature attribute](/feature_attribute "wikilink") is called
    (G)(g)eometry, this property does not have to be configured (since
    version 7.206).
-   ***SymbolSize***: Defines the size in pixels for point data in the
    [GeoDMS](/GeoDMS "wikilink") map view. See [Visualisation
    Style](/Visualisation_Style "wikilink") for point data
-   ***SymbolWorldSize***: Defines the worldsize in the coordinate
    system unit for point data in the [GeoDMS](/GeoDMS "wikilink") map
    view. See [Visualisation Style](/Visualisation_Style "wikilink") for
    point data
-   ***SymbolColor***: Defines the color in rgb values for point data in
    the [GeoDMS](/GeoDMS "wikilink") map view. See [Visualisation
    Style](/Visualisation_Style "wikilink") for point data
-   ***SymbolIndex***: Defines the index value in the font for point
    data in the [GeoDMS](/GeoDMS "wikilink") map view. See
    [Visualisation Style](/Visualisation_Style "wikilink") for point
    data
-   ***SymbolFont***: Defines the font for point data in the
    [GeoDMS](/GeoDMS "wikilink") map view. See [Visualisation
    Style](/Visualisation_Style "wikilink") for point data
-   ***PenWidth***: Defines the width in pixels for arc data in the
    [GeoDMS](/GeoDMS "wikilink") map view. See [Visualisation
    Style](/Visualisation_Style "wikilink") for arc data
-   ***PenWorldWidth***: Defines the worldwidth in the coordinate system
    unit for arc data in the [GeoDMS](/GeoDMS "wikilink") map view. See
    [Visualisation Style](/Visualisation_Style "wikilink") for arc data
-   ***PenColor***: Defines the color in rgb values for arc data in the
    [GeoDMS](/GeoDMS "wikilink") map view. See [Visualisation
    Style](/Visualisation_Style "wikilink") for arc data
-   ***PenStyle***: Defines the style for arc data in the
    [GeoDMS](/GeoDMS "wikilink") map view. See [Visualisation
    Style](/Visualisation_Style "wikilink") for arc data
-   ***BrushColor***: Defines the color in rgb values for the interior
    of polyon data in the [GeoDMS](/GeoDMS "wikilink") map view. See
    [Visualisation Style](/Visualisation_Style "wikilink") for polygon
    data
-   ***HatchStyle***: Defines the style for the interior of polyon data
    in the [GeoDMS](/GeoDMS "wikilink") map view. See [Visualisation
    Style](/Visualisation_Style "wikilink") for polygon data
-   ***LabelText***: Defines the labels as strings for point and polygon
    data in the [GeoDMS](/GeoDMS "wikilink") map view. See
    [Visualisation Style](/Visualisation_Style "wikilink") for labels
-   ***LabelSize***: Defines the size in pixels for labels in the
    [GeoDMS](/GeoDMS "wikilink") map view. See [Visualisation
    Style](/Visualisation_Style "wikilink") for labels
-   ***LabelWorldSize***: Defines the worldsize in the coordinate system
    unit for labels in the [GeoDMS](/GeoDMS "wikilink") map view. See
    [Visualisation Style](/Visualisation_Style "wikilink") for labels
-   ***LabelColor***: Defines the color in rgb values for labels in the
    [GeoDMS](/GeoDMS "wikilink") map view. See [Visualisation
    Style](/Visualisation_Style "wikilink") for labels
-   ***LabelFont***: Defines the font for labels in the
    [GeoDMS](/GeoDMS "wikilink") map view. See [Visualisation
    Style](/Visualisation_Style "wikilink") for labels
-   ***MinPixSize***: Defines the lower limit of the scale range to
    visualise a layer. See Scale dependent visualisation
-   ***MaxPixSize***: Defines the upper limit of the scale range to
    visualise a layer. See Scale dependent visualisation