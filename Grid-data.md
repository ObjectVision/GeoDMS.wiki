Grid data are numeric or boolean one-dimensional attributes for a two-dimensional [[domain unit]]. In GeoDMS applications, grid data is often spatial, meaning they describe a rectangle of the earth surface.

The spatial reference of grid data is derived from the [projection](projection "wikilink") information of the domain unit.

Grid data in GeoDMS projects can be read from the following formats:

-   [[GeoTiff]] format (advised format)
-   BMP (undocumented)
-   [[ASCII Grid]]
-   [[Arc Info Binary Grid]]

## Gdal.grid StorageManager

GeoTiff and Arc Info Binary Grid files can be read with the gdal.grid [[StorageManager]]. This StorageManager also supports reading other formats. These other formats are not tested (yet).

## GeoDMS Specific StorageManager

The GeoDMS also contains other StorageManagers to:

-   Read data from and write to GeoTiff files.
-   Read data from and write to BMP files (undocumented).
-   Read data from and write to ASCII Grid files.
-   Read data from and write to [[FSS]] files.

## Grid Domain

Attributes of grid domains are usually stored in source files with grid data formats and read  from and/or written to with a grid [[StorageManager]], see the next example:

<pre>
container Nuts2
:  StorageName     = "%sourceDataDir%/EUCS_100m/nuts2_100m/Nuts2.tif"
,  StorageReadOnly = "True"
{
   attribute&lt;Geography/Regions/Nuts2All&gt; GridData (Geography/Lamb100mGrid)
   attribute&lt;Geography/Regions/Nuts2All&gt; ReadData (domain_grid);
}
</pre>

The GridData [[attribute]] reads the whole GeoTiff file, the [[projection]] information is read from the Nuts2All.tifw file. This information need to match with the configured projection of the Geography/Lambert100mGrid.

The ReadData attribute reads a selection of the GeoTiff file, based on the configured domain_grid. If ony data for a selection is needed, use this  attribute, as it reads much faster.

Most functions in the GeoDMS apply to attributes of both one-dimensional as well as grid domains. The [[Grid functions]] apply only to attributes of grid domains.
