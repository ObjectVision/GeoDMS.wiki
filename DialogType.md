Together with the [[DialogData]] property, this property defines how data is visualised. The following options are available:

-   ***class_breaks***: Marks an attribute as the class breaks of a classification scheme: the start value of each class, in the values unit of the data that it classifies. See [[Classification]]. When the domain unit of such an attribute cannot be shown in a map (see Map below), as with the class unit of a classification scheme, the [[TreeView]] shows it with the palette icon and _Default View_ (see [[Main menu]]) opens the [[Classification and Palette editor]] on it. An attribute with the value `Classification` gets neither.
-   ***Map***: This option is configured for domain units, to inform the GeoDMS that all data items with this domain unit can be visualised in a map view. The DialogData property should refer to the attribute with the geographical data configured. If the [[feature attribute]] is called geometry or Geometry, this property does not have to be configured.
-   ***SymbolSize***: Defines the size in pixels for point data in the GeoDMS map view. See [[Visualisation Style]] or [[Visualisation Style for Point visualisation|Point visualisation]].
-   ***SymbolWorldSize***: Defines the worldsize in the coordinate system unit for point data in the GeoDMS map view. See [[Visualisation Style]] or [[Visualisation Style for Point visualisation|Point visualisation]].
-   ***SymbolColor***: Defines the color in rgb values for point data in the GeoDMS map view. See [[Visualisation Style]] or [[Visualisation Style for Point visualisation|Point visualisation]].
-   ***SymbolIndex***: Defines the index value in the font for point data in the GeoDMS map view. See [[Visualisation Style]] or [[Visualisation Style for Point visualisation|Point visualisation]].
-   ***SymbolFont***: Defines the font for point data in the GeoDMS map view. See [[Visualisation Style]] or [[Visualisation Style for Point visualisation|Point visualisation]].
-   ***PenWidth***: Defines the width in pixels for arc data in the GeoDMS map view. See [[Visualisation Style]] or [[Visualisation Style for Arc visualisation|Arc visualisation]].
-   ***PenWorldWidth***: Defines the worldwidth in the coordinate system unit for arc data in the GeoDMS map view. See [[Visualisation Style]] or [[Visualisation Style for Arc visualisation|Arc visualisation]].
-   ***PenColor***: Defines the color in rgb values for arc data in the GeoDMS map view. See [[Visualisation Style]] or [[Visualisation Style for Arc visualisation|Arc visualisation]].
-   ***PenStyle***: Defines the style for arc data in the GeoDMS map view. See [[Visualisation Style]] or [[Visualisation Style for Arc visualisation|Arc visualisation]].
-   ***BrushColor***: Defines the color in rgb values for the interior of polygon data in the GeoDMS map view. See [[Visualisation Style]] or [[Visualisation Style for Polygon visualisation|Polygon visualisation]].
-   ***HatchStyle***: Defines the style for the interior of polygon data in the GeoDMS map view. See [[Visualisation Style]] or [[Visualisation Style for Polygon visualisation|Polygon visualisation]].
-   ***LabelText***: Defines the labels as strings for point and polygon data in the GeoDMS map view. See [[Visualisation Style]] or [[Visualisation Style for Label visualisation|Label visualisation]].
-   ***LabelSize***: Defines the size in pixels for labels in the GeoDMS map view. See [[Visualisation Style]] or [[Visualisation Style for Label visualisation|Label visualisation]].
-   ***LabelWorldSize***: Defines the worldsize in the coordinate system unit for labels in the GeoDMS map view. See [[Visualisation Style]] or [[Visualisation Style for Label visualisation|Label visualisation]].
-   ***LabelColor***: Defines the color in rgb values for labels in the GeoDMS map view. See [[Visualisation Style]] or [[Visualisation Style for Label visualisation|Label visualisation]].
-   ***LabelFont***: Defines the font for labels in the GeoDMS map view. See [[Visualisation Style]] or [[Visualisation Style for Label visualisation|Label visualisation]].
-   ***MinPixSize***: Defines the lower limit of the scale range to visualise a layer. See [[Scale dependent visualisation]].
-   ***MaxPixSize***: Defines the upper limit of the scale range to visualise a layer. See [[Scale dependent visualisation]].
-   ***XAxis***: Configure this option for an attribute of a [[domain unit]] to name it as the X axis of the charts of that domain: a Scatter, Line or Bar Chart of another attribute of the domain opens with it on the horizontal axis instead of the row number. See [[Main menu]], section View, and [[Domain unit example]].

The GeoDMS GUI also reads the following values, each as the [[visualisation style|Visualisation Style]] that it stands for. A new configuration uses the name of the style itself.

-   ***Palette***: SymbolColor on a layer of points or a network, PenColor on a layer of arcs, BrushColor on a layer of polygons or a grid, and LabelColor in the Classification and Palette editor that Default View opens.
-   ***Labels***: LabelText.
-   ***FontPalette***: SymbolFont on a layer of points or a network, LabelFont on other layers and in the Classification and Palette editor that Default View opens.
-   ***SizePalette***: both SymbolSize and LabelSize.
-   ***CharacterIndexPalette***: SymbolIndex.

## since version

The value XAxis since 20.26.0; a feature attribute called geometry needs no value Map since 7.206