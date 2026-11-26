Gdalwrite.grid is the part of [[GDAL]], used to write [[grid data]]. 

We test and support (options for) the following formats:
- [[GeoTiff]]

A grid with a rotated or sheared georeference, as [[gdal.grid]] can read one, is refused with the error *writing ...: a rotated or sheared grid georeference cannot be written yet*. See [[projection]].

## since version

7.408

## see also
- [[gdal.grid]]
- [[gdalwrite.vect]]

## files written by older versions

A GeoDMS before 20.23.1 wrote a grid with a rotated or sheared georeference as if it were axis-aligned, without an error, so such a file has a wrong georeference.