Since version 6.045 The GeoDMS includes the [GDAL](https://en.wikipedia.org/wiki/GDAL) library as a [[StorageManager]] collection to read multiple (spatial) data formats.

Since version 7.400, GeoDMS uses GDAL 3 (regular updates, with [Microsoft's vcpkg package manager](https://vcpkg.io/en/packages.html)). Data can now both be read as well as written to with GDAL.   

## GDAL in the GeoDMS

In the GeoDMS the following GDAL StorageManagers are in use:

- [[gdal.vect]] to read [[vector data]] and non-spatial data
- [[gdal.grid]] to read [[grid data]]
- [[gdalwrite.vect]] to write vector data and non-spatial data
- [[gdalwrite.grid]] to write grid data

## formats

GDAL support the following [raster drivers](https://gdal.org/drivers/raster/) and [vector drivers](https://gdal.org/drivers/vector/).

In the following table is described which formats are tested/documented by us. Other formats may also work, but are not (yet) supported.

## Formats

| format                                | read | write |
|---------------------------------------|------|-------|
| [[gdal.vect]]                         |      |       |
| [[csv]]                               | x    | x     |
| [[dbf]]                               | x    | x     |
| [[FileGeoDatabase]]                   | x    |       |
|  GeoJSON                              | x    | x     |
| [[geopackage]]                        | x    | x     |
| gml                                   | x    | x     |
| pbf (OSM)                             | x    |       |
| [[ESRI shapefile]] (point, arc, poly) | x    | x     |
| [[gdal.grid]]                         |      |       |
| [[GeoTiff]]                           | x    | x     |

### driver selection

As it is possible to read multiple data formats with GDAL, a specific driver needs to be chosen to open a dataset.

The default behavior is that GDAL tries to open the dataset based on the the file/database extension. The first driver that successfully manages to open the given dataset is used for further reading. It is possible to overrule this driver, e.g. if you want to open a dataset specifically with the netCDF driver use:

<pre>
parameter&lt;string&gt; GDAL_Driver : ['netCDF'];
</pre>


## options

There are various open options and read options available to modify the behavior of the driver. The available options are mostly driver specific, consult the [raster drivers](https://gdal.org/drivers/raster/) and [vector drivers](https://gdal.org/drivers/vector/) specification of the driver they are interested in to see what options are supported. For instance when opening a csv file, the following option can be configured to inform the GeoDMS the .csv file does not contain a header.

```
unit<uint32> optionSet := range(uint32, 0, 1);
attribute<string> GDAL_Options (optionSet) : [ 'HEADERS=NO'];
```

GDAL_Options can be combined, e.g. example the configuration of a geoTiff with LZW compression, predictor level 2 and multithreading, the configuration looks as follows:

```
unit<uint32> optionSet := range(uint32, 0, 3);
attribute<string> GDAL_Options (optionSet): ['NUM_THREADS=ALL_CPUS', 'COMPRESS=LZW', 'PREDICTOR=2'];
```

