Each [[GDAL]] driver has a set of specific options to modify the behavior of the driver. Consult the [vector drivers](https://gdal.org/drivers/vector) and/or [raster drivers](https://gdal.org/drivers/raster/) specification of the driver to see what options are supported.

An important distinction is made between open/read options for reading data with GDAL and creations options for writing data with GDAL.

## open/read options

Open/read options are configured as [[parameter]] (1 option) or [[attribute]] (1 or more options) with as [[tree item name]]: _GDAL_Options_.  

If configured as attribute the [[domain unit]] is usually named: optionSet.  

The following examples show how to configure the option for a [[csv]] file that it does <B>not</B> contain a header:

<pre>
1. parameter&lt;string&gt; GDAL_Options: [ 'HEADERS=NO'];

2. unit&lt;uint32&gt; optionSet := range(uint32, 0, 1);
   attribute&lt;string&gt; GDAL_Options (optionSet) : [ 'HEADERS=NO'];
</pre>

GDAL_Options can be combined, e.g. example the configuration of a geoTiff with LZW compression, predictor level 2 and multithreading, the configuration looks as follows:

```
unit<uint32> optionSet := range(uint32, 0, 3);
attribute<string> GDAL_Options (optionSet): ['NUM_THREADS=ALL_CPUS', 'COMPRESS=LZW', 'PREDICTOR=2'];
```

