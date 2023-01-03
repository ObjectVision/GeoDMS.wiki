Since version 7.400, GeoDMS uses the latest GDAL version shipped with Microsoft's vcpkg package manager, see [Here](https://vcpkg.io/en/packages.html) for version details. This leads to new capabilities in terms of reading and writing. And more flexibility and control for the GeoDMS user to interact with the ever growing available set of dataset formats. These new capabilities mostly follow from the added raster and vector drivers used to open various data formats such as GeoPackage (.gpkg), Geography Markup Language (.gml) and OSM Database Format (.pbf) amongst others. GDAL provides
lists of available [raster drivers](https://gdal.org/drivers/raster/) and [vector drivers](https://gdal.org/drivers/vector/). The driver that GDAL uses and the open and read options can be specified by the user or the user can rely on default behavior.

### Driver selection

The driver that GDAL uses to open a dataset can be determined in two ways: default behavior and user specified. In the default behavior GDAL tries to open the dataset given by the user by sequentially going over the available drivers. The first driver that successfully manages to open the given dataset is used for further reading. In the user
specified way, the user determines the driver as a [[string|String]] [[parameter|Parameter]] called "GDAL_Driver"; if you want to open a dataset specifically with the netCDF driver use:

<pre>
parameter&lt;string&gt; GDAL_Driver : ['netCDF'];
</pre>

### Open/write options

Now we know how to control the driver selection, there are various open options and read options available to modify the behavior of the driver. The available options are mostly driver specific, and users should consult the [raster drivers](https://gdal.org/drivers/raster/) and
[vector drivers](https://gdal.org/drivers/vector/) specification of the driver they are interested in to see what options are supported. For instance when opening a GTiff that is compressed using DEFLATE or LZMA we see in the [GTiff Open Options section](https://gdal.org/drivers/raster/gtiff.html#open-options) that it may be worth to use a multi-threading approach when opening this type
of compression. In order to use all threads for opening we can specify the Open options in GeoDMS as follows:

<pre>
parameter&lt;string&gt; GDAL_Options: ['NUM_THREADS=ALL_CPUS'];
</pre>

For writing the driver that GDAL uses is determined just as in the open case in a default- and user specified way. In the default case, the driver is derived from the filename extension, a lookup is performed internally to match the extension to the GDAL driver shortname; also found in the driver lists provided by GDAL. Some datasets such as ESRI
Shapefile support a folder as [[StorageName]] to store multiple layers of a dataset, here the user should specify the driver as "[ESRI Shapefile](https://gdal.org/drivers/vector/shapefile.html#vector-shapefile)".
As an example, imagine we are done processing [[Grid Data]] and want to write the results to GTiff. We want to use LZW compression with predictor level 2 and multithreading. For this we again make use the GDAL_Options [[String]] list to specify these options to GDAL:

<pre>
unit&lt;uint32&gt; optionSet := range(uint32, 0, 3);
attribute&lt;string&gt; GDAL_Options (optionSet): ['NUM_THREADS=ALL_CPUS', 'COMPRESS=LZW', 'PREDICTOR=2'];
</pre>

### Layer Creation Options

Some drivers, such as the CSV driver configure the options not at GDALDataSet level but at layer level. See for instance [here](https://gdal.org/drivers/vector/csv.html?highlight=csv#creation-issues)  for a description of the CSV driver layer options. These options can be passed in a similar way as GDAL_Options:

<pre>
parameter&lt;string&gt; GDAL_LayerCreationOptions: ['SEPARATOR=SEMICOLON'];
</pre>

## Grid Data

For the full list of GDAL raster drivers see [here](https://gdal.org/drivers/raster/index.html).

### read

The syntax for reading from a raster dataset remains unchanged, an example is shown below:

<pre>
unit&lt;uint32&gt; grid_uint32
: StorageName     = "%SourceDataDir%/intput/tiff_uint32.tif"
, StorageType     = "gdal.grid"
, DialogData      = "units/point_rd"
, StorageReadOnly = "True"
{
   attribute&lt;uint8&gt; GridData;
}
</pre>

With the added flexibility to read only the nth band by specifying the band using the [[SqlString]] property:

<pre>
unit&lt;uint32&gt; grid_uint8_nth_band
: StorageName     = "%SourceDataDir%/intput/tiff_uint32.tif"
, StorageType     = "gdal.grid"
, DialogData      = "units/point_rd"
, StorageReadOnly = "True"
{
   attribute&lt;uint8&gt; Red     : SqlString="BANDS=1";
   attribute&lt;uint8&gt; Blue    : SqlString="BANDS=2";
   attribute&lt;uint8&gt; Green   : SqlString="BANDS=3";
   attribute&lt;uint8&gt; Magenta : SqlString="BANDS=4";
}
</pre>

### write

The syntax for writing [Grid Data](Grid_Data "wikilink") to a storage with optional driver and write options specification you must use the gdalwrite.grid storage manager:

<pre>
parameter&lt;string&gt; GDAL_Driver : ['GTiff'];
unit&lt;uint32&gt; optionSet := range(uint32, 0, 3);
attribute&gt;string&gt; GDAL_Options (optionSet) : ['NUM_THREADS=ALL_CPUS', 'COMPRESS=LZW', 'PREDICTOR=2'];

unit&lt;uint32&gt; write_grid_uint32
: StorageName     = "%SourceDataDir%/output/tiff_uint32.tif"
, StorageType     = "gdalwrite.grid"
, DialogData      = "units/point_rd"
, StorageReadOnly = "False"
{
   attribute&lt;uint32&gt; GridData := grid_uint32/GridData;
}
</pre>

### netCDF

At the moment the netCDF format is not fully supported as the driver stores the various rasters as subdatasets. NetCDF can be read directly  however, by specifying the name of the raster of interest as [[StorageName]]. This name can for instance be obtained using QGIS and requesting the properties of the netCDF raster of interest:

<pre>
parameter&lt;string&gt; GDAL_Driver : ['netCDF'];
unit&lt;uint32&gt; grid_uint32
: StorageName     = "NETCDF:\"D:/SourceData/RegressionTests/fileformats/sresa1b_ncar_ccsm3-example.nc\":area"
, StorageType     = "gdal.grid"
, DialogData      = "units/point_rd"
, SyncMode        = "True"
, StorageReadOnly = "True"
{
   attribute&lt;uint32&gt; GridData;
}
</pre>

## Vector data

### read

For reading vector data, we advice in most cases to use the [[gdal.vect]] [[StorageManager]]

<pre>
container dbf  
: StorageName     = "%projDir%/data/GDAL/dbf.dbf"
, StorageType     = "gdal.vect"
, SyncMode        = "None"
, StorageReadOnly = "True"
{
  attribute&lt;int32&gt;   IntegerAtt (domain);
  attribute&lt;float32&gt; FloatAtt   (domain);
  attribute&lt;string&gt;  StringAtt  (domain);
}
</pre>

With of course the addition of more exotic dataformats such as [OSM PBF](https://gdal.org/drivers/vector/osm.html) where lets say we want to allow for in memory filesize of 500MB instead of the default 100MB,
following the OSM driver [open options](https://gdal.org/drivers/vector/osm.html#open-options):

<pre>
unit&lt;uint32&gt; optionSet := range(uint32, 0, 1);
attribute&lt;string&gt; GDAL_Options (optionSet) : ['MAX_TMPFILE_SIZE=500'];

container osm
: StorageName     = "%projdir%/data/flevoland-latest.osm.pbf"
, StorageType     = "gdal.vect"
, StorageReadOnly = "True"
, SyncMode        = "AllTables"
{
}
</pre>

And in order to configure the right projection for all dataitems to be read from a storage, users can configure the [[DialogData]] [[Property]]:

<pre>
container SingleLayerDataset
: StorageName     = "%localDataProjDir%/regr_results/test.gpkg"
, StorageType     = "gdal.vect"
, StorageReadOnly = "True"
, DialogData      = "Geography/rdc_meter"
, SyncMode        = "AllTables"
{
}
</pre>

More examples for reading csv data files can be found on our [[csv]] page.

### write

For writing vector data, we advice in most cases to use the gdal.vect StorageManager

The syntax for writing [[Vector data]] to a storage expects a structure in GDAL terminology of layers and fields, which translates to [[unit|units]] and [data item]] in GeoDMS terminology.

<pre>
container SingleLayerDataset
: StorageName     = "%localDataProjDir%/regr_results/test.gpkg"
, StorageType     = "gdalwrite.vect"
, StorageReadOnly = "False"
{
   unit&lt;uint32&gt; point
   {
       attribute&lt;dpoint&gt; geometry := EsriShape/Point/PointSet/geometry;
       attribute&lt;string&gt; name     := EsriShape/Point/PointSet/name;
       attribute&lt;point&gt;  id       := id(.);
   }
}
</pre>

This also works for a dataset with multiple layers, with point(OGRPoint), arc(OGRLineString) and polygon(OGRPolygon) geometries:

<pre>
container MultiLayerDataset
:  StorageName     = "%localDataProjDir%/regr_results/test.gpkg"
,  StorageType     = "gdalwrite.vect"
,  StorageReadOnly = "False"
{
    unit&lt;uint32&gt; point
    {
       attribute&lt;dpoint&gt; geometry := EsriShape/Point/PointSet/geometry;
       attribute&lt;string&gt; name     := EsriShape/Point/PointSet/name;
       attribute&lt;point&gt;  id       := id(.);
    }

    unit&lt;uint32&gt; arc
    {
       attribute&lt;dpoint&gt; geometry (arc) := EsriShape/Arc/ArcSet/geometry;
       attribute&lt;string&gt; name     := EsriShape/Arc/ArcSet/name;
       attribute&lt;arc&gt;    id       := id(.);
    }

    unit&lt;uint32&gt; polygon
    {
       attribute&lt;dpoint&gt;  geometry (polygon) := EsriShape/Polygon/PolygonSet/geometry;
       attribute&lt;string&gt;  name     := EsriShape/Polygon/PolygonSet/name;
       attribute&lt;polygon&gt; id       := id(.);
    }
}
</pre>

And lastly writing a unit as a single layer is also supported:

<pre>
unit&lt;uint32&gt; point := EsriShape/Point/PointSet 
, StorageName     = "%localDataProjDir%/regr_results/test.gpkg"
, StorageType     = "gdalwrite.vect"
, StorageReadOnly = "False"
{
   attribute&lt;dpoint&gt; geometry := EsriShape/Point/PointSet/geometry;
   attribute&lt;string&gt; name     := EsriShape/Point/PointSet/name;
   attribute&lt;point&gt;  id       := id(.);
}
</pre>

More examples for writing csv data files can be found on our [[csv]] page.

### Todo

-   Add write support for a single dataitem
-   fix issue with writing to file geodatabase (as configured in storage/regression.dms)
-   store and reuse the selected GDAL driver after closing and reopening the same dataset

More information on issues related to specific formats can be found at the [[GDAL update issues]] page.

## related issues

-   [issue: 215](https://www.geodms.nl/mantis/view.php?id=215)
-   [issue: 153](https://www.geodms.nl/mantis/view.php?id=153)
-   [issue: 148](https://www.geodms.nl/mantis/view.php?id=148)

## fixed issues

-   [issue: 259](https://www.geodms.nl/mantis/view.php?id=259)
-   [issue: 233](https://www.geodms.nl/mantis/view.php?id=233)
-   [issue: 110](https://www.geodms.nl/mantis/view.php?id=110)
-   [issue 152](https://www.geodms.nl/mantis/view.php?id=152)
-   [issue: 59](https://www.geodms.nl/mantis/view.php?id=59)
-   [issue: 46](https://www.geodms.nl/mantis/view.php?id=46)
-   [issue: 244](https://www.geodms.nl/mantis/view.php?id=244)
-   [issue: 41](https://www.geodms.nl/mantis/view.php?id=41)