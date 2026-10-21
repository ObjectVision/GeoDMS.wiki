_[[Configuration examples]] Domain unit/Table_

The one-dimensional (table) [[domain unit]] corresponds to what in a database usually is called a table. The domain unit defines the table and the **number** ([[cardinality]]) and **order** of entries. [[Attributes|attribute]] of this table have the configured unit as domain unit.

## configuration

Domain units can be configured in a GeoDMS configuration in three ways:

### explicitly configuring the cardinality and order in the configuration

*example*
```
unit<uint8> direction: nrofrows = 4
{
   attribute<string> name  : ['North','East','South','West'];
   attribute<string> label := Name;
}
```

In this example the domain unit direction is configured with 4 entries (rows).

- The attribute *name* is used to name each entry in the table (it is advised to use name for an attribute, of which the values can be used as [[tree item]] names, see also [[naming conventions]]).
- An attribute with as name: *label* is configured. This is advised, as these labels are presented every time the id of the domain or a [[relation]] towards this domain is requested in a table. The label is presented after each [[index number|index numbers]] between normal brackets. The labels are not copied to the clipboard or exported.

  The same attribute names the rows elsewhere in the GUI: **since GeoDMS 20.19.0** along the horizontal axis of a Scatter, Line or Bar Chart, and **since GeoDMS 20.23.1** in the legend of a Pie Chart. See [[Main menu]], section View. An attribute named *LabelText* is read where *label* is absent.
- An attribute with the [[DialogType]] *XAxis* names the X axis of the charts of this domain. **Since GeoDMS 20.26.0** a Scatter, Line or Bar Chart of another attribute of the domain opens with that attribute on the horizontal axis instead of the row number; **Use as X axis ...** in the pop-up menu of the layer control still changes it. For a table of travel options, for instance:

  ```
  unit<uint32> Option: nrofrows = 3
  {
     attribute<float32> Price      : [2.5, 4.0, 7.5];
     attribute<float32> TravelTime : [55, 40, 30], DialogType = "XAxis";
     attribute<string>  label      : ['bus', 'train', 'car'];
  }
  ```

  The chart of *Price* plots price against travel time. A domain unit defined as another one, `unit<uint32> D := Option`, takes the X axis of *Option*, as it takes its *label*. See [[Main menu]], section View.

For domain units with a small number of elements, this way of configuring is fine. If the number of entries/rows and/or attributes increases, a configuration for a more user friendly way of editing the data is presented in the tabular data paragraph of the [[configuration file]] page, used as [[data source]].

### deriving the [[cardinality]] and order with an [[expression]]

*Example*

```
unit<uint32> region := unique(GridDomain/regioncode);
```

In this example the domain unit region is derived from the unique occurrences of the regioncode attribute of a GridDomain domain unit.

We advise to use the [[unique]] function mainly to explore your dataset. If the set of entries of a domain is known, configure this set explicitly (example 1). This makes the configuration less dependent on the occurrences of (all) values in your data and the indexing persistent.

Apart from the unique function, domain units are also often defined with the [[select_with_org_rel]], [[combine]] or [[union_unit]] functions.

### deriving the cardinality and order from a [[storage|data source]]

*Example*

```
unit<uint32> region
: StorageName = "%SourceDataProjDir%/region.shp"
, StorageType = "gdal.vect";
```

In this example the cardinality and order of the values in the domain unit are derived from the region [[Shapefile|ESRI Shapefile]].

If source data is read from a storage, this is the advised way of configuring the domain.