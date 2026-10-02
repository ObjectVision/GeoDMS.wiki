Dbf files are [dBase](https://nl.wikipedia.org/wiki/DBASE) files, used as part of the [[ESRI shapefile]] or as separate data file.

In reading and writing dbf files, the [[value types|value type]] of the [[values units|values unit]] of the [[attributes|attribute]] should match with the data types of the attributes in the dbf file.

The following value types can be used for dbf data:
- (u)int8/16/32/64 for byte, integer and long integer
- float32/64 for single/double
- bool for boolean
- string for string

Other data/value types can not be read from (e.g. date) or written to (e.g. all Point Group types) dbf storages.

**Since GeoDMS 20.22.0** the dbf StorageManager reads and writes int64 and uint64, the value types to use for ids of 16 to 18 digits. Before, it read every value of such an attribute as 0, without an error. The values are read as integers, so they stay exact above 2^53, where a float64 would round them. Where the dbf StorageManager derives the value type of a column itself, as with [[SyncMode]], a numeric column without decimals that is wider than 10 digits, N(11,0) to N(19,0), now becomes int64 instead of int32; N(10,0), the usual width of an ESRI long integer, stays int32.

## Read
The GeoDMS supports two ways of reading dbf files:

- gdal.vect: we advise to use the gdal.vect StorageManager to read dbf files as it supports [[segmented|tile]] data, see the next subparagraph.
- dbf StorageManager

### gdal.vect
The following example shows how to read a .dbf file with [[gdal.vect]].

#### example:
```
unit<uint32> table: StorageName = "%projDir%/data/DBF.dbf"
,  StorageType     = "gdal.vect"
,  StorageReadOnly = "True"
{
  attribute<int32>   IntegerAtt;
  attribute<float32> FloatAtt;
  attribute<bool>    BoolAtt;
  attribute<string>  StringAtt;
}
```

### dbf storagemanager
The following example shows how to read a .dbf file with the dbf storagemanager.

#### example:
```
unit<uint32> table: StorageName = "%projDir%/data/DBF.dbf"
,  StorageReadOnly = "True"
{
   attribute<int32>   IntegerAtt;
   attribute<float32> FloatAtt;
   attribute<bool>    BoolAtt;
   attribute<string>  StringAtt;
}
```

**Since GeoDMS 20.22.0** a numeric field that holds only blanks or `*` characters, the way dBase, ESRI and GDAL store a NULL, is read as [[null]]. Before, a single such field failed the whole column with the error *unexpected character in parsing '...' as numeric*.

**Since GeoDMS 20.22.0** the dbf StorageManager reads a column a block of records at a time, where it used to seek to every single field. Reading a table of 200000 records with 10 numeric columns went from about 7 seconds to under half a second on one machine; the larger the table, the more this saves.

## Write
The GeoDMS supports two ways of writing dbf files:
- gdalwrite.vect: we advise to use the gdalwrite.vect StorageManager to write dbf files, see the next subparagraph.
- dbf StorageManager

_Be aware: the names of attributes written to a .dbf file may not exceed 10 characters, as the .dbf file does not support longer fields._

We advise to write attributes to dbf file that do not have [[null]] values, as strange results might occur. Use the [[MakeDefined]] function to convert null values to a specific missing data value for your dbf file.  

### gdalwrite.vect
The following example shows how to write a .dbf file with the [[gdalwrite.vect]].

#### example:
```
unit <uint32> pc6_export := src/pc6
,  StorageName     = "%localDataProjDir%/export_table.dbf"
,  StorageType     = "gdalwrite.vect"
,  StorageReadOnly = "false"
{
   attribute<uint32>  IntegerAtt := const(1, .);
   attribute<float32> FloatAtt   := const(1f, .);
   attribute<string>  StringAtt  := const('A', .);
   attribute<bool>    BoolAtt    := const(true, .);
}
```

### dbf storagemanager
The following example shows how to write a .dbf file with the dbf storagemanager.

#### example:
```
unit <uint32> pc6_export := src/pc6
,  StorageName     = "%localDataProjDir%/export_table.dbf"
,  StorageReadOnly = "false"
{
   attribute<uint32>  IntegerAtt := const(1, .);
   attribute<float32> FloatAtt   := const(1f, .);
   attribute<string>  StringAtt  := const('A', .);
   attribute<bool>    BoolAtt    := const(true, .);
}
```
