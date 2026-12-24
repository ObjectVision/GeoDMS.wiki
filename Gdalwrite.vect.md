Gdalwrite.vect is the part of [[GDAL]], used to write [[vector data]] and non-spatial data. 

We test and support (options for) the following formats:
- [[csv]]
- [[dbf]]
- [[ESRI Shapefile]]
- [[geopackage]]

## a layer is written complete

A vector layer is written with all its storable [[attribute|attributes]], also when only one of them is requested: writing one attribute of a gdalwrite.vect [[container]] brings the other columns of the same layer and its [[geometry]] into the write, so the file is complete whichever column triggered it. A column that is also requested elsewhere, such as a column of a container that GeoDmsRun was asked for, or that another requested item is calculated from, is calculated by that request, and the layer is written when the last of its columns is ready; the other columns are calculated along with the first. An attribute that fails to calculate takes no part in the write and gets no field, rather than blocking the file.

An item that names one attribute of a gdalwrite.vect layer in its [[ExplicitSuppliers]] waits for the whole layer, so it finds the file written. No other column of that layer can then be calculated from that item: that is a circular dependency, which is reported as an invalid recursion.

A column of the layer itself that names another column of that layer in its ExplicitSuppliers does not wait for the whole layer, since the column is written in the same write as the layer; its ExplicitSuppliers only make that other column be calculated first.

A written attribute may refer to another written attribute of the same layer: the other columns are brought into play when the layer is actually written, not when a column comes under [[interest]].

A written column carries the engine's canonical spelling of its [[attribute]] name, which for a name that case-folds onto one of the engine's own names (`value`, `attr`, `unit`, `item`, `param`, `nrofrows`, a [[value type]]) is lower case: an attribute configured as `Value` produces a column named `value`. See [[case sensitivity|Tree-item-name]] for the rule and for what it means for consumers that read a column by its exact name.

## the geometry column may have any name

The column that carries a layer's [[geometry]] is recognized by its [[composition]], `polygon`, `arc`, a point or `multipoint`, and not by its name. A geometry under another name, say `region (polygon)`, gives its layer that geometry type and its features their shape. A column with composition `multipoint` is written as a MultiPoint per feature.

A geometry is not a field: the driver writes it as coordinates, so the field types of the driver say nothing about it, and a shapefile stores those coordinates as doubles whichever point [[value type]] the model uses.

A geometry [[attribute]] with its own `.shp` [[StorageName]] next to a `.dbf` on the [[domain unit]] is not a gdalwrite.vect configuration unless you say so: it needs `StorageType = "shp"`, the [[ESRI Shapefile]] storage manager, which writes the one attribute it is configured on and leaves the .dbf to the domain unit. Writing it with gdalwrite.vect instead makes GDAL create a whole layer, .dbf included, on top of the .dbf that the domain unit writes.

## polygon rings are closed on write

Every ring of a [[polygon]] is written closed: where the value does not repeat a ring's first point at the end, gdalwrite.vect appends it before handing the ring to GDAL. Closure is what the ESRI Shapefile specification and OGC simple features require, and GDAL does not add the point itself.

## unsigned integers

The field types of GDAL are signed. An attribute with [[value type]] uint32 or uint64 is written as a 64-bit integer (Integer64), so each uint32 value fits; a uint64 value from 2^63 on stops the write with an error. A `.gdb` stores such a field as a float64, with a warning of GDAL, unless the layer creation option `TARGET_ARCGIS_VERSION=ARCGIS_PRO_3_2_OR_LATER` is given; a float64 holds integers up to 2^53 exactly.

## a layer is written in one transaction

A layer is written in one transaction where the driver has them, such as GeoPackage, PostGIS and SQLite: when writing fails, none of the layer is kept. A layer written to a `.gdb` (OpenFileGDB, which emulates a transaction by backing up the layer's files) is backed up once, not once per [[tile]]. A driver without transactions, such as ESRI Shapefile or CSV, writes every feature directly.

## see also
- [[gdal.vect]]
- [[gdalwrite.grid]]
- [[tree item name]] - case folding of written column names

## files written by older versions

A layer that a version before 20.17.0 wrote on the request of a single attribute has its other columns as `<null>` columns and features without [[geometry]]; write it again. A version before 20.19.0 writes a column in the spelling of its configuration, so an attribute `Value` gives a column `Value`; see [[case sensitivity|Tree-item-name]].

A version before 20.19.2 recognizes the geometry column of a layer only by the name `geometry`. Under another name, a layer written as a whole is created without a geometry field and without an error: its features have no shape, and for a shapefile only the `.dbf` appears next to the configured `.shp`; write such a file again. Version 20.19.1 refuses a layer with such a geometry column, and versions 20.19.0 and 20.19.1 refuse a geometry attribute that carries its own `StorageName`, with

```
GDAL Error: driver ESRI Shapefile does not support writing of values type fpoint
```

because these versions measure the column against the creation field types of the driver, and no OGR field type corresponds to `fpoint`, `dpoint` or `spoint`. On these versions, name the geometry column `geometry`, as the examples on this wiki do. A version before 20.23.1 does not take a `multipoint` column for a geometry, whatever its name, and refuses the write as if the column were a field of a type the driver cannot store.

A version before 20.19.2 writes each ring as it is held, so a single-ring polygon that the model left open produces a file with an unclosed ring. See [[ESRI Shapefile]] for why only single-ring values can be affected, and for what to do with such a file.

A version before 20.23.1 commits a transaction per [[tile]], also when writing fails, so a failed export of such a version can leave part of a layer behind, which its next run then updates in place.

Versions 20.17.0 up to and including 20.19.0 raise the error *"Cannot start ChangeInterest while doing ChangeInterest; check for recursive dependencies"* when one written attribute of a layer refers to another written attribute of the same layer, for example:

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

On those versions, let both attributes refer to the source directly (`RekenstapNaam := org_rel->name;`) instead of to the sibling column.

Versions 20.19.1 up to and including 20.31.0 calculate the other columns of a layer without the [[ExplicitSuppliers]] of the items those columns are calculated from. A column calculated from an item that waits through ExplicitSuppliers for another export or for a command, such as a [[gdal.vect]] read-back of a file that another gdalwrite.vect container writes, then reads that file before it is written. When that file does not exist yet, the column takes no part in the write: the log shows the GDAL error of the read-back, but the run still ends with exit code 0 when the requested item does not use the column. When a file of an earlier run is still there, the column is written from that old file, without an error. Write such a file again, with a later version or with the work-around below. On those versions, give the gdalwrite.vect container itself the ExplicitSuppliers that its columns wait for, and let whatever uses the file wait for the container as a whole rather than for one of its attributes:

```
container Export : StorageName = "='%LocalDataDir%/result.parquet'", StorageType = "gdalwrite.vect", ExplicitSuppliers = "ReadBack"
{
	attribute<uint32> a (Results) := id(Results) * 2;
	attribute<uint32> b (Results) := ReadBack/v;  // ReadBack waits through ExplicitSuppliers for another export
}
parameter<uint32> error_code := exec_ec(command), ExplicitSuppliers = "Export";  // the container, not Export/a
```

Version 20.32.0 stops with *"Invalid Recursion in UpdateMetaInfo detected"* when a column of a layer names another column of the same layer in its [[ExplicitSuppliers]] ([issue 1428](https://github.com/ObjectVision/GeoDMS/issues/1428)). On that version, leave out that ExplicitSupplier: the layer is written in one go, so the order of its columns makes no difference to the file.

## since version

7.408
