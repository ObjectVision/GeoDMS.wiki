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

