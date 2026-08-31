Gdalwrite.vect is the part of [[GDAL]], used to write [[vector data]] and non-spatial data. 

Gdalwrite.vect is available since version 7.408.

We test and support (options for) the following formats:
- [[csv]]
- [[dbf]]
- [[ESRI Shapefile]]
- [[geopackage]]

## a layer is written complete

**Since GeoDMS 20.17.0** a vector layer is written with all its storable [[attribute|attributes]], also when only one of them is requested. Before 20.17.0, requesting a single attribute of a gdalwrite.vect [[container]] wrote the other columns of the same layer as `<null>` columns (and left features without their [[geometry]]); now the other columns are calculated and written along, so the file is complete regardless of which column triggered the write. An attribute that fails to calculate takes no part in the write and gets no field, rather than blocking the file.

**Versions 20.17.0 up to and including 20.19.0** raise the error *"Cannot start ChangeInterest while doing ChangeInterest; check for recursive dependencies"* when one written attribute of a layer refers to another written attribute of the same layer, for example:

```
container Export : StorageName = "='%LocalDataDir%/result.csv'", StorageType = "gdalwrite.vect"
{
	unit<uint8> sel := select_with_org_rel(condition)
	{
		attribute<string> name          := org_rel->name;
		attribute<string> RekenstapNaam := name;  // refers to a sibling column: error in 20.17.0 .. 20.19.0
	}
}
```

**Since GeoDMS 20.19.1** this works again: the companion columns are brought into play when the layer is actually written, instead of when a column comes under [[interest]]. On the affected versions, the workaround is to let both attributes refer to the source directly (`RekenstapNaam := org_rel->name;`) instead of to the sibling column.

**Since GeoDMS 20.19.0** a written column carries the engine's canonical spelling of its
[[attribute]] name, which for a name that case-folds onto one of the engine's own names
(`value`, `attr`, `unit`, `item`, `param`, `nrofrows`, a [[value type]]) is lower case: an
attribute configured as `Value` produces a column named `value`. See
[[case sensitivity|Tree-item-name]] for the rule, the measured before/after, and what it means
for consumers that read a column by its exact name.

## see also
- [[gdal.vect]]
- [[gdalwrite.grid]]
- [[tree item name]] - case folding of written column names
