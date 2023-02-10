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

- gdal.vect: for most shape files, we advice to use gdal.vect (see next subparagraph) to read csv files as it:
    - is faster
    - is more generic
    - is shorter to configure
    - supports segmented data.
- shapefile/dbf [[StorageManager]]

### gdal.vect

#### examples 
<details><summary>Examples on how to configure point, polygon and arc data:</summary>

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
</details>

Gdal.vect StorageManager supports [[segmented|segment]] data. If the file has more than 50.000 records, [[tiled domain]] with segments of maximum 50.000 entries will be made.

If your dbf file already contains an attribute named geometry, use another attribute name for the data from the .shp file, for instance geom.

#### options

Since GeoDMS version 7408, GDAL options (GDAL_Options) can be configured for reading different ESRI Shapefiles. 

See: <https://gdal.org/drivers/vector/shapefile.html#vector-shapefile> for a full list of all open options.

## Shapefile StorageManager

Shapefiles can also be read from or written to with the GeoDMS specific Shapefile StorageManager. This  StorageManager is only advised for writing data (reading is supported for backward compatibility).

### examples (for [[point]] and [[polygon]])

<pre>
unit&lt;uint32&gt; location: StorageName = "%projDir%/data/location.dbf"
{
   attribute&lt;point_rd&gt; location : StorageName = "%projDir%/data/location.shp";
   attribute&lt;string&gt;   name;
}

unit&lt;uint32> region: StorageName = "%projDir%/data/region.dbf"
{
   attribute&lt;point_rd&gt; region (polygon) : StorageName = "%projDir%/data/region.shp";
   attribute&lt;string&gt;   name;
}
</pre>

With this StorageManager the dbf file is configured as StorageName of the domain unit. The number of elements is read from this
file. As with the gdal.vect StorageManager, the DialogType property is configured to *Map* and The DialogData property to the [[feature
attribute]].

The feature attribute with the coordinates is configured as subitem of the domain_unit. This attribute is read from or written to the explicitly configured .shp file. The shx file is not explicitly configured, but the file needs to be available in the same folder as the shp file.