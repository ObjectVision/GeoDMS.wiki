---
title: PropertyList
permalink: /PropertyList/
---

This page contains a complete list of all
[property](/property "wikilink") definitions.

-   Bold [properties](/property "wikilink") can be configured to (some)
    [tree items](/tree_item "wikilink")
-   Italic [properties](/property "wikilink") are derived properties,
    not meant to be configured

Be aware, not all properties apply to all item types.

## all properties

-   **Cdf**: a classification scheme for a [values
    unit](/values_unit "wikilink") or [data
    item](/data_item "wikilink"). If configured to a [values
    unit](/values_unit "wikilink"), all [data
    items](/data_item "wikilink") with this [values
    unit](/values_unit "wikilink") will use the classification (by
    default) in map and graph views. If the cdf property is configured
    to a [data item](/data_item "wikilink"), it is used in a graph or
    map view of this [data item](/data_item "wikilink") and overrules a
    cdf property configured to the [values
    unit](/values_unit "wikilink") of the [data
    item](/data_item "wikilink"). The cdf property always needs to refer
    to the ClassBreaks item of a classification scheme.
-   *ConfigFileColNr*: the vertical column position of the configured
    item in the configuration file.
-   *ConfigFileLineNr*: the horizontal line position of the configured
    item in the configuration.
-   *ConfigFileName*: the name of the configuration file, including the
    relative path from the configuration directory of the project.
-   **Descr**: a description for a [tree item](/tree_item "wikilink")
    that is shown in the detail pages and as tool tip. It is advised to
    keep a description limited to one sentence. More descriptive
    information can better be stored in a (HTML) file and configured as
    metadata with the url property.
-   **DialogData**: Used in combination with the DialogType property to
    configure information on how to present [data
    items](/data_item "wikilink"). If the DialogType property is
    configured to Map, the DialogData should refer to the data item to
    which the geographic data is configured. This is needed to inform
    the [GeoDMS](/GeoDMS "wikilink") how to visualise the geographic
    [domain unit](/domain_unit "wikilink") of the requested [data
    item](/data_item "wikilink"). The DialogData property can also be
    configured for a [values unit](/values_unit "wikilink") describing
    the coordinate system used for map views. In that case the
    DialogData can be configured with one or multiple
    [attribute](/attribute "wikilink")(s) refering to geographic
    information. These [attributes](/attribute "wikilink") will then be
    grouped into a background layer that is by default presented in each
    map view.
-   **DialogType**: Together with the DialogData property, this property
    defines how data is visualised. The following options are available:
    -   Classification: Defines a ClassBreaks item of a classification
        scheme. Configure this option for ClassBreaks items, to inform
        the [GeoDMS](/GeoDMS "wikilink") the
        [attribute](/attribute "wikilink") is used for class boundaries
        of classifications and can be viewed/modified with the
        Classification and Palette editor in the [GeoDMS
        GUI](/GeoDMS_GUI "wikilink"). See ClassBreaks item in a
        classification scheme for more information on ClassBreaks items.
    -   BrushColor: Defines a style item of a classification scheme.
        Configure this option for palette items, to inform the
        [GeoDMS](/GeoDMS "wikilink") the
        [attribute](/attribute "wikilink") is used for the definition of
        colors in classifications and can be viewed/modified with the
        (Classification and) Palette editor in the [GeoDMS
        GUI](/GeoDMS_GUI "wikilink"). See Visualisation style items in a
        classification scheme for more information on palette items.
    -   Labels: Defines a labels item of a classification scheme.
        Configure this option for labels items, to inform the
        [GeoDMS](/GeoDMS "wikilink") the
        [attribute](/attribute "wikilink") is used for the labels in
        classifications and can be viewed/modified with the
        (Classification and) Palette editor in the [GeoDMS
        GUI](/GeoDMS_GUI "wikilink"). See Labels item in a
        classification scheme for more information on labels items.
    -   Map: This option is configured for [domain
        units](/domain_unit "wikilink"), to inform the
        [GeoDMS](/GeoDMS "wikilink") that all [data
        items](/data_item "wikilink") with this [domain
        unit](/domain_unit "wikilink") can be visualised in a map view.
        The DialogData property should refer to the [feature
        attribute](/feature_attribute "wikilink") .
    -   SymbolSize: Defines the size in pixels for
        [point](/point "wikilink") data in the [GeoDMS
        GUI](/GeoDMS_GUI "wikilink") map view. See Visualisation styles
        for [point](/point "wikilink") data
    -   SymbolWorldSize: Defines the worldsize in the coordinate system
        unit for [point](/point "wikilink") data in the [GeoDMS
        GUI](/GeoDMS_GUI "wikilink") map view. See Visualisation styles
        for [point](/point "wikilink") data
    -   SymbolColor: Defines the color in rgb values for
        [point](/point "wikilink") data in the [GeoDMS
        GUI](/GeoDMS_GUI "wikilink") map view. See Visualisation styles
        for [point](/point "wikilink") data
    -   SymbolIndex: Defines the index value in the font for
        [point](/point "wikilink") data in the [GeoDMS
        GUI](/GeoDMS_GUI "wikilink") map view. See Visualisation styles
        for [point](/point "wikilink") data
    -   SymbolFont: Defines the font for [point](/point "wikilink") data
        in the [GeoDMS GUI](/GeoDMS_GUI "wikilink") map view. See
        Visualisation styles for [point](/point "wikilink") data
    -   PenWidth: Defines the width in pixels for [arc](/arc "wikilink")
        data in the [GeoDMS GUI](/GeoDMS_GUI "wikilink") map view. See
        Visualisation styles for [arc](/arc "wikilink") data
    -   PenWorldWidth: Defines the worldwidth in the coordinate system
        unit for [arc](/arc "wikilink") data in the [GeoDMS
        GUI](/GeoDMS_GUI "wikilink") map view. See Visualisation styles
        for [arc](/arc "wikilink") data
    -   PenColor: Defines the color in rgb values for
        [arc](/arc "wikilink") data in the [GeoDMS
        GUI](/GeoDMS_GUI "wikilink") map view. See Visualisation styles
        for [arc](/arc "wikilink") data
    -   PenStyle: Defines the style for [arc](/arc "wikilink") data in
        the [GeoDMS GUI](/GeoDMS_GUI "wikilink") map view. See
        Visualisation styles for [arc](/arc "wikilink") data
    -   BrushColor: Defines the color in rgb values for the interior of
        [polygon](/polygon "wikilink") data in the [GeoDMS
        GUI](/GeoDMS_GUI "wikilink") map view. See Visualisation styles
        for [polygon](/polygon "wikilink") data
    -   HatchStyle: Defines the style for the interior of
        [polygon](/polygon "wikilink") data in the [GeoDMS
        GUI](/GeoDMS_GUI "wikilink") map view. See Visualisation styles
        for [polygon](/polygon "wikilink") data
    -   LabelText: Defines the labels as strings for point and
        [polygon](/polygon "wikilink") data in the [GeoDMS
        GUI](/GeoDMS_GUI "wikilink") map view. See Visualisation styles
        for labels
    -   LabelSize: Defines the size in pixels for labels in the [GeoDMS
        GUI](/GeoDMS_GUI "wikilink") map view. See Visualisation styles
        for labels
    -   LabelWorldSize: Defines the worldsize in the coordinate system
        unit for labels in the [GeoDMS GUI](/GeoDMS_GUI "wikilink") map
        view. See Visualisation styles for labels
    -   LabelColor: Defines the color in rgb values for labels in the
        [GeoDMS GUI](/GeoDMS_GUI "wikilink") map view. See Visualisation
        styles for labels
    -   LabelFont: Defines the font for labels in the [GeoDMS
        GUI](/GeoDMS_GUI "wikilink") map view. See Visualisation styles
        for labels
    -   MinPixSize: Defines the lower limit of the scale range to
        visualise a layer. See Scale dependent visualisation
    -   MaxPixSize: Defines the upper limit of the scale range to
        visualise a layer. See Scale dependent visualisation
-   **DisableStorage**: Property used to configure whether or not a
    [data item](/data_item "wikilink") needs to be stored in an external
    storage. If a storage is configured to an item (or any parent item),
    the property definition: DisableStorage ="True" indicates the
    current item will not be stored in an external storage.
-   [*DomainUnit*](/domain_unit "wikilink"): The domain unit of a [data
    item](/data_item "wikilink") indicates the entity for which the
    [data item](/data_item "wikilink") is available. This [domain
    unit](/domain_unit "wikilink") is configured between () brackets for
    all [attributes](/attribute "wikilink") (not for
    [parameters](/parameter "wikilink")). A [domain
    unit](/domain_unit "wikilink") is usually configured in a Units
    container.
-   **ExplicitSupplier**: This item creates a dependency relation
    towards another item, that needs to be updated first, before the
    current item is updated.
-   **Expr**: The [expression](/expression "wikilink") property is used
    to configure a calculation rule for a tree item.
-   **FreeData**: This Boolean property determines if data results that
    are maintained in the [CalcCache](/CalcCache "wikilink") will be
    stored persistent or will be released after their interest count
    goes down to zero. The result data for [data
    items](/data_item "wikilink") with a calculation rule are by default
    stored persistent if they are stored in the
    [CalcCache](/CalcCache "wikilink"). [Data
    items](/data_item "wikilink") that are read by a
    [StorageManager](/StorageManager "wikilink") are by default not
    persistent. Intermediate results are never persistent. Non
    persistent [CalcCache](/CalcCache "wikilink") data is stored in the
    subfolder tmp of the CalcCache folder. In combination with the
    KeepData = "True" property, the FreeData="True" condition determines
    that calculated data will be freed at the end of a project session
    but not earlier. See also: [CalcCache](/CalcCache "wikilink") Guide.
-   *FullName*: This property is derived from the name of the [tree
    item](/tree_item "wikilink") and it's hierarchical structure (all
    parent container item names). The property is not meant to be
    configured.
-   *HasCalculator*: Read only property indicating if the [data
    item](/data_item "wikilink") has an
    [expression](/expression "wikilink") configured or the item is the
    result of an [expression](/expression "wikilink") configured to the
    [parent item](/parent_item "wikilink").
-   *InHidden*: The property inHidden is derived from the configured
    isHidden = "True" property for the item itself or to any parent of
    the item. The inHidden property indicates if a item is visible
    (false) or not visible (true) in the user mode.
-   *InTemplate*: This property is derived from a parent property for
    which the IsTemplate property is configured. With the InTemplate
    property is indicated if the item is part of a calculation scheme,
    that can not be calculated.
-   *IsEndogenous*: The read only property IsEndogenous = "True"
    indicates a data item is calculated and not read from a source file.
-   *IsHidden*: The property isHidden = "True" hides tree items in the
    user mode (in the administrator mode, also hidden items are visible)
    in the [GeoDMS GUI](/GeoDMS_GUI "wikilink"). The option is meant to
    hide items that are not relevant to and end user.
-   *IsLoadable*: Read only property indicating if exogenous [data
    items](/data_item "wikilink") can be read from external source
    files, a [StorageManager](/StorageManager "wikilink") is configured
    for the [data item](/data_item "wikilink") and the property
    DisableStorage is not configured to be true.
-   *IsStorable*: Read only property indicating if endogenous [data
    items](/data_item "wikilink") can be stored, a storage manager is
    configured for the [data item](/data_item "wikilink") and the
    property DisableStorage is not configured to be true.
-   *IsTemplate*: This property need to be configured to the
    [container](/container "wikilink") item representing a calculation
    scheme. With this property is indicated that the item to which this
    poperty is configured and all it's subitems represent a scheme that
    can not be updated. The property also needs to be configured to
    inform the [GeoDMS GUI](/GeoDMS_GUI "wikilink") this item represents
    a calculation scheme (necessary for the case generator).
-   **KeepData**: This property can be set to true for calculations that
    are time consuming. If set to true the results of a calculation are
    kept in memory after being calculated once.
-   **Label**: This property is used to present the item in the [GeoDMS
    GUI](/GeoDMS_GUI "wikilink") (except for the treeview in which the
    [tree item](/tree_item "wikilink") name is used). In the legend of
    the Map view, the header of the table view etc the label is used (if
    configured, else the name is used). In the label all characters are
    allowed, but it is advised to keep the size of the label limited.
-   *Name*: This property is derived from the name of the tree item as
    it is configured in the [GeoDMS](/GeoDMS "wikilink") configuration
    files
-   *NrSubitems*: A derived property indicating the number of first
    level subitems or a tree item.
-   **ParamData**: This property is used for case parameters. The
    content depends on the configuration of the accompanying ParamType
    property:
    -   If ParamType is configured to Numeric, ParamData indicates the
        [values unit](/values_unit "wikilink") of the numeric value.
    -   If ParamType is configured to ItemList, ParamData describes the
        [container](/container "wikilink") which subitems are presented
        in the combo box.
    -   If ParamType is configured to ExprList, ParamData contains the
        [expression](/expression "wikilink") resulting in a set of
        items, presented in the combo box.
    -   If ParamType is configured to SimilarList, ParamData describes
        the [container](/container "wikilink") that must match with
        ohter 'similar' containers based on their subitems. Furthermore
        the property is used for case
        [containers](/container "wikilink") to indicate in which
        subcontainer of the cases container the resulting cases will be
        available.
-   **ParamType**: This property is used for case parameters. The
    following options are available:
    -   NumericList : A textbox is shown to specify a numeric value, the
        [values unit](/values_unit "wikilink") need to be configured in
        the ParamData property.
    -   ItemList : a combobox is shown to select from the list of
        subitems from the [container](/container "wikilink") configured
        in the ParamData property.
    -   ExprList : a combobox is shown to select from the options
        resulting from the [expression](/expression "wikilink"), comma
        separated ([expressions](/expression "wikilink") for this
        property are usually configured with the asexprList operator).
    -   SimilarList : a comboxbox is shown to select from the
        [containers](/container "wikilink") that match the configured
        [container](/container "wikilink") for the ParamData property.
        The match must be on the number of items, [values
        units](/values_unit "wikilink") and [domain
        units](/domain_unit "wikilink") of the items. If the
        "$AllValues" condition is configured in the
-   **ParamData** property (; separated), the condition about matching
    [values unit](/values_unit "wikilink") does not apply. This also
    applies to the condition "$AllDomains" with regard to the configured
    domain units. Default, cases are not expanded so Similarlist does
    not result in matches within not yet expanded case. By adding the
    condition "$ExpandCases" all configured cases are first expanded and
    also searched through.
-   **Password**: Password that needs to be specified for a connection
    string towards an odbc source
-   *SortByName*: Property used to indicate if the [GeoDMS
    GUI](/GeoDMS_GUI "wikilink") should present all subitems in a
    alphabetic sequence instead of the sequence of the items in the
    configuration file. The default value = false (no alphabetic order).
-   **Source**: This property is used to configure descriptive
    information for the source data used in a GeoDMS configuration.
    Source descriptions can be relevant for reporting purposes. The
    configured source property is presented in the Source Description
    tab for each data item in which this source item is used (based on
    the derived dependencies).
-   **[SqlString](/SqlString "wikilink")**: This property is configured
    for Data sources, at the table/query level. A valid SQL Statement
    need to be configured. All data selections statements are valid,
    statements that modify tables (like SELECT INTO, UPDATE etc) are not
    valid.
-   StartupDesktop: obsolete
-   **[StorageName](/StorageName "wikilink")**: primary data used in the
    [GeoDMS](/GeoDMS "wikilink") is usually stored in external storages.
    With the StorageName property a reference towards a primary data
    source is configured (in most cases a filename).
-   **[StorageReadOnly](/StorageReadOnly "wikilink")**: The
    StorageReadOnly property is used to indicate if a storage is only
    configured to read from (not to write to).
-   **[StorageType](/StorageType "wikilink")**: This property indicates
    the [StorageManager](/StorageManager "wikilink") used to read and
    write the data, e.g. ASCII grid, BMP, DBF, ODBC. The
    [StorageType](/StorageType "wikilink") property only has be
    configured if it cannot be derived from the file extension.
-   **StoreData**:This property configured to the value True explicitly
    stores [data items](/data_item "wikilink") that will not be stored
    in the [CalcCache](/CalcCache "wikilink") on disk, according to the
    [CalcCache](/CalcCache "wikilink") rules.
-   **SyncMode**: This property is used to indicate which sources are
    read from a storage with multiple tables/attributes. The SyncMode
    property can be configured in three different modes:
    -   All: all tables and queries are read from the database,
        independent on what is configured in the GeoDMS configuration.
    -   Attr: only tables configured are read from the database, but
        from these table all attributes
    -   None: only tables and attribute configured are read from the
        database
-   *TableType*: Read only property derived from the ODBC storage
    manager indicating if the source is a table or query
    -   TCalculationShemaCalculator: property used by the
        [GeoDMS](/GeoDMS "wikilink") to store lay out information on the
        saved lay out of a calculation scheme.
    -   TSubitemShemaCalculator: property used by the
        [GeoDMS](/GeoDMS "wikilink") to store lay out information on the
        saved lay out of a subitem scheme.
    -   TSupplierShemaCalculator: property used by the
        [GeoDMS](/GeoDMS "wikilink") to store lay out information on the
        saved lay out of a supplier scheme.
-   **Url**: the url property is used to configure relevant background
    information, stored in files on the local machine (preferably html,
    but other formats that can be viewed on the local machine are
    allowed as well). The file configured in the url property is shown
    in the Metadata detail page if the tree item is selected in the tree
    view, or if a subitem is selected, for which no url property is
    configured.
-   **UserName**: User name that needs to be specifief for a connection
    string towards an odbc source
-   **Using**: The Using statement is used to refer to other branches in
    the tree in order to find tree items in expressions, without having
    to specify a full name.
-   **ValueComposition**: This property describes is used for [data
    items](/data_item "wikilink") with point [value
    types](/value_type "wikilink"). It describes if each instance of the
    data item consits of one (single) point, for point data like
    dwellings, services, or a set of [points](/point "wikilink") (poly),
    for lines or [polygons](/polygon "wikilink") like roads or
    administrative areas.
-   **[ValuesUnit](/ValuesUnit "wikilink")**: The values unit describes
    in which unit a [data item](/data_item "wikilink") is expressed
    (meter, second, Euro etc). [Values units](/Values_unit "wikilink")
    are configured between \< and > brackets after the keywords
    [attribute](/attribute "wikilink") or
    [parameter](/parameter "wikilink").
-   **ViewAction**: If a case is specified with the case generator in
    the [GeoDMS GUI](/GeoDMS_GUI "wikilink"), a resulting data item can
    be viewed in mapview, datagrid dynacube etc. This item and the type
    need to be configured in the ViewAction property.