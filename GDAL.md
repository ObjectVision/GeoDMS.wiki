The GeoDMS includes the [GDAL](https://en.wikipedia.org/wiki/GDAL) library as a [[StorageManager]] collection to read multiple (spatial) data formats.

GeoDMS uses GDAL 3, kept up to date with [Microsoft's vcpkg package manager](https://vcpkg.io/en/packages.html). Data can be read from as well as written to data sources with GDAL.

## formats

GDAL supports the following [raster](https://gdal.org/drivers/raster/) and [vector](https://gdal.org/drivers/vector/) drivers.

The following table shows which formats are tested/documented. Other formats may also work, but are not (yet) supported.
The second and third column indicates which StorageType to use for the format.

| format                                | read          | write              |
|---------------------------------------|---------------|--------------------|
| [[csv]]                               | [[gdal.vect]] | [[gdalwrite.vect]] |
| [[parquet]]                           | [[gdal.vect]] | [[gdalwrite.vect]] |
| [[dbf]]                               | [[gdal.vect]] | [[gdalwrite.vect]] |
| [[ESRI shapefile]] (point, arc, poly) | [[gdal.vect]] | [[gdalwrite.vect]] |
| [[geopackage]]                        | [[gdal.vect]] | [[gdalwrite.vect]] |
| GeoJSON                               | [[gdal.vect]] | [[gdalwrite.vect]] |
| gml                                   | [[gdal.vect]] | [[gdalwrite.vect]] |
| [[FileGeoDatabase]]                   | [[gdal.vect]] |                    |
| [[pbf (OSM)]]                         | [[gdal.vect]] |                    |
| [[GeoTiff]]                           | [[gdal.grid]] | [[gdalwrite.grid]] |


### driver selection

As it is possible to read multiple data formats with GDAL, a specific driver needs to be chosen to open a dataset.

The default behavior is that GDAL tries to open the dataset based on the file/database extension. The first driver that successfully manages to open the given dataset is used for further reading. It is possible to overrule this driver, e.g. if you want to open a dataset specifically with the netCDF driver use:

```
parameter<string> GDAL_Driver : ['netCDF'];
```

### options
There are various driver specific [[options|GDAL Options]] available to modify the behavior of a driver. 

### development
For known issues with GDAL, especially with writing data, see [[gdal update issues]].


