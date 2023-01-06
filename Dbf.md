DBF files can be read and written with with the gdal.vect & gdalwrite.vect [[StorageManager]] and the DBF StorageManager.

## DBF StorageManager

Example:
<pre>
unit&lt;uint32&gt; Table: StorageName = "%projDir%/data/DBF.dbf",
{
   attribute&lt;int32&gt;    IntegerAtt;
   attribute&lt;float32&gt;  FloatAtt;
   attribute&lt;bool&gt;     BoolAtt;
   attribute&lt;string&gt;   StringAtt;
}
</pre>

## Gdal.vect StorageManager

It is advised to use the gdal.vect StorageManager for reading large DBF files as it supports segmented data.

Example:
<pre>
unit&lt;uint32&gt; Table
: StorageName = "%projDir%/data/DBF.dbf",
, StorageType = "gdal.vect"
{
  attribute&lt;int32&gt;   IntegerAtt;
  attribute&lt;float32&gt; FloatAtt;
  attribute&lt;bool&gt;    BoolAtt;
  attribute&lt;string&gt;  StringAtt;
}
</pre>

[[Value types|Value_Type]] for dbf storages the value types of the [[values units|values_unit]] in the GeoDMS should match with regard to the data types of the attributes in the dbf file.

The following value types are allowed for the dbf data types:

-   (u)int8/16/32/64 for byte, integer and long integer
-   float32/64 for single/double
-   bool for boolean
-   string for string

Other data types (for example date) can not (yet) be read from dbf storages.