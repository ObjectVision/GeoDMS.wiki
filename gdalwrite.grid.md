Gdalwrite.grid is the part of [[GDAL]], used to write [[grid data]]. 

We test and support (options for) the following formats:
- [[GeoTiff]]

A grid with a rotated or sheared georeference, as [[gdal.grid]] can read one, is refused with the error *writing ...: a rotated or sheared grid georeference cannot be written yet*. See [[projection]].

A raster file needs at least one row and one column, so a grid whose [[domain unit]] has no elements is refused with an error that names the file, before GDAL makes it.

## since version

7.408

## see also
- [[gdal.grid]]
- [[gdalwrite.vect]]

## files written by older versions

A GeoDMS before 20.23.1 wrote a grid with a rotated or sheared georeference as if it were axis-aligned, without an error, so such a file has a wrong georeference.

A GeoDMS before 20.30.0 could write a grid whose domain has no elements as a raster of 2 by 2 pixels with an infinite origin, without an error.