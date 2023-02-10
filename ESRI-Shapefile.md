[ESRI Shapefiles](https://en.wikipedia.org/wiki/Shapefile) are used to store [[vector data]] and related [[attribute]] data.

The ESRI Shapefile format always consists of (at least) three accompanying files, with the extensions:
- .shp: containing the geographical coordinates([[feature attribute]]).
- .shx: containing a spatial index.
- .dbf: containing tabular information describing the shapes. If a logical entity (like countries) consists of multiple shapes, the relation between the shapes and the logical entity is usually stored in this .dbf file.

Optionally a .prj file is als available, containing the [projection](https://en.wikipedia.org/wiki/Map_projection) information.
This file is at the moment not (yet) used by the GeoDMS (projection information is configured explicitly in the GeoDMS).

The GeoDMS supports at the moment (multi)[[point]], [[arc]] and [[polygon]] types ([Shape types](https://en.wikipedia.org/wiki/Shapefile): 1,3, 5 and 8).

## Read

The GeoDMS supports two ways of reading ESRI Shapefiles:

- gdal.vect: for most shape files, we advice to use [[gdal.vect]] (see next subparagraph) to read csv files as it:
    - is faster
    - is more generic 
    - is shorter to configure
    - supports open options 
    - supports segmented data (If the file has more than 50.000 records, [[tiled domain]] with segments of maximum 50.000 entries will be made)
- shapefile/[[dbf]] [[StorageManager]]

### gdal.vect

#### examples 
<details><summary>how to configure reading point, polygon and arc data with gdal.vect:</summary>

<pre>
unit&lt;uint32&gt; location
:  StorageName = "%projDir%/vectordata/points.shp"
,  <B>StorageType = "gdal.vect"</B>
{
   attribute&lt;point_rd&gt; geometry;
   attribute&lt;string&gt;   name;
}

unit&lt;uint32&gt; region
:  StorageName = "%projDir%/vectordata/region.shp"
,  <B>StorageType = "gdal.vect"</B>
{
   attribute&lt;point_rd&gt; geometry (<B>polygon</B>);
   attribute&lt;string&gt;   name;
}

unit&lt;uint32&gt; road
:  StorageName = "%projDir%/vectordata/road.shp"
,  <B>StorageType = "gdal.vect"</B>
{
   attribute&lt;point_rd&gt; geometry (<B>arc</B>);
   attribute&lt;string&gt;   name;
}
</pre>

The .shp file is configured as [[StorageName]] for the [[domain unit]].

The .dbf and .shx files are not explicitly configured, but need to be available in the same folder as the .shp file. 

The difference between the configuration of points, arcs and polygons is the configured [[composition type|composition]].

If your dbf file already contains an attribute named geometry, use another attribute name for the data from the .shp file, for instance geom.
</details>

#### options

[[GDAL options]] can be configured for reading different ESRI Shapefiles. 

See: <https://gdal.org/drivers/vector/shapefile.html#vector-shapefile> for a full list of all open options.

### shapefile/dbf StorageManager

Shapefiles can also still be read from or written to with the GeoDMS specific shapefile/dbf StorageManagers (mainly for backward compatibility).

#### examples 
<details><summary>how to configure reading point, polygon and arc data with shapefile/dbf StorageManager:</summary>

<pre>
unit&lt;uint32&gt; location: StorageName = "<B>%projDir%/data/location.dbf</B>"
{
   attribute&lt;point_rd&gt; geometry: StorageName = "<B>%projDir%/data/location.shp</B>";
   attribute&lt;string&gt;   name;
}

unit&lt;uint32> region: StorageName = "<B>%projDir%/data/region.dbf</B>"
{
   attribute&lt;point_rd&gt; region (<B>polygon</B>): StorageName = "<B>%projDir%/data/region.shp</B>";
   attribute&lt;string&gt;   name;
}

unit&lt;uint32&gt; road:  StorageName = "<B>%projDir%/data/road.dbf</B>"
{
   attribute&lt;point_rd&gt; geometry (<B>arc</B>): StorageName = "<B>%projDir%/data/road.shp</B>";
   attribute&lt;string&gt;   name;
}
</pre>

The dbf file is configured as StorageName of the domain unit. The number of elements is read from this file. 

The feature attribute with the coordinates is configured as subitem of the domain unit. This attribute is read from or written to the explicitly configured .shp file. The .shx file is not configured, the file needs to be available in the same folder as the .shp file.

The difference between the configuration of points, arcs and polygons is the configured [[composition type|composition]].
</details>

## Write

The GeoDMS supports two ways of writing ESRI Shapefiles:

- gdalwrite.vect: for most shape files, we advice to use [[gdalwrite.vect]] (see next subparagraph) to write csv files as it:
    - is faster
    - is more generic 
    - is shorter to configure
    - supports open options 
- shapefile/dbf StorageManager

### gdalwrite.vect

#### examples 
<details><summary>how to configure reading point, polygon and arc data with gdal.vect:</summary>

<pre>
unit&lt;uint32&gt; location
:  StorageName = "%projDir%/vectordata/points.shp"
,  <B>StorageType = "gdal.vect"</B>
{
   attribute&lt;point_rd&gt; geometry;
   attribute&lt;string&gt;   name;
}

unit&lt;uint32&gt; region
:  StorageName = "%projDir%/vectordata/region.shp"
,  <B>StorageType = "gdal.vect"</B>
{
   attribute&lt;point_rd&gt; geometry (<B>polygon</B>);
   attribute&lt;string&gt;   name;
}

unit&lt;uint32&gt; road
:  StorageName = "%projDir%/vectordata/road.shp"
,  <B>StorageType = "gdal.vect"</B>
{
   attribute&lt;point_rd&gt; geometry (<B>arc</B>);
   attribute&lt;string&gt;   name;
}
</pre>

Attributes of all value types, except for values types of the point group, are written to a csv file. This applies to both the direct as the indirect [[subitems|Subitem]].

The resulting file will contain one header line with the name of each attribute. By default a semicolon is used as seperator and all attributes will be double quoted.
</details>

#### options

[[GDAL Options]] can be configured for writing different csv files. 

See: <https://gdal.org/drivers/vector/csv.html?highlight=csv> for a full list of all creation options.

<details><summary>Examples on how to configure write options:</summary>

<pre>
container comma
{
   unit&lt;uint32> optionSet := range(uint32, 0, 1);
   attribute&lt;string> GDAL_LayerCreationOptions (optionSet) : <B>["SEPARATOR=COMMA"]</B>;

   uni&lt;<uint32> pc6_export := src/pc6
   ,  StorageName     = "%localDataProjDir%/export_comma.csv"
   ,  StorageType     = "gdalwrite.vect"
   ,  StorageReadOnly = "false"
   {
      attribute&lt;uint32&gt;  IntegerAtt := const(1, .);
      attribute&lt;float32&gt; FloatAtt   := const(1f, .);
      attribute&lt;string&gt;  StringAtt  := const('A', .);
      attribute&lt;bool&gt;    BoolAtt    := const(true, .);
   }
}

container geometry_as_wkt
{
   unit&lt;uint32&gt; optionSet := range(uint32, 0, 3);
   attribute&lt;string> GDAL_LayerCreationOptions (optionSet) : 
      <B>["GEOMETRY=AS_WKT", "GEOMETRY_NAME=GEOMETRY", "CREATE_CSVT=YES"]</B>;

   unit&lt;uint32&gt; poly := EsriShape/Polygon
   ,  StorageName     = "%localDataProjDir%/poly.csv"
   ,  StorageType     = "gdalwrite.vect"`
   ,  StorageReadOnly = "false"`
   {
      attribute&lt;fpoint&gt; geometry (poly) := EsriShape/Polygon/Geometry;
      attribute&lt;string&gt; label           := EsriShape/Polygon/Label;
   }
}
</pre>

The first example show how to configure a csv file with a comma as separator.

The second example shows how you can also write a [[vector|Vector]] [[geometry]] to a csv file (point, line and polygon). The data will be written als
well-known textformat (WKT).

The second option in this examples configures the name in the csv file with the WKT. The third option indicates that a .csvt is also written 
with exported attribute names.

We advice to use different containers for configuring csv files with different creation options.
</details>
