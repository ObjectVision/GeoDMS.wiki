Dbf files are [dBase](https://nl.wikipedia.org/wiki/DBASE) files, used as part of the [[ESRI shapefile]] or as separate data file.

## read
The GeoDMS supports two ways of reading dbf files:

- gdal.vect: we advice to use the gdal.vect StorageManager to read dbf files as it supports [[tile|segmented]] data, see the next subparagraph.
- dbf StorageManager

### gdal.vect
The following example shows how to read a .dbf file with the [[gdal.vect]] [[StorageManager]] .

example:
<pre>
unit&lt;uint32&gt; table
: StorageName = "%projDir%/data/DBF.dbf",
<B>, StorageType = "gdal.vect"</B>
{
  attribute&lt;int32&gt;   IntegerAtt;
  attribute&lt;float32&gt; FloatAtt;
  attribute&lt;bool&gt;    BoolAtt;
  attribute&lt;string&gt;  StringAtt;
}
</pre>

### dbf storagemanager

example:
<pre>
unit&lt;uint32&gt; table: StorageName = "%projDir%/data/DBF.dbf",
{
   attribute&lt;int32&gt;    IntegerAtt;
   attribute&lt;float32&gt;  FloatAtt;
   attribute&lt;bool&gt;     BoolAtt;
   attribute&lt;string&gt;   StringAtt;
}
</pre>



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

[[Value types|value type]] for dbf storages the value types of the [[values units|values unit]] in the GeoDMS should match with regard to the data types of the attributes in the dbf file.

The following value types are allowed for the dbf data types:

-   (u)int8/16/32/64 for byte, integer and long integer
-   float32/64 for single/double
-   bool for boolean
-   string for string

Other data types (for example date) can not (yet) be read from dbf storages.