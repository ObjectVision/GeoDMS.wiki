Gdalwrite.grid is the part of [[GDAL]], used to write [[grid data]]. 

Gdalwrite.grid is available since version 7.408.

We test and support (options for) the following formats:
- [[GeoTiff]]

**Since GeoDMS 20.23.1** a grid with a rotated or sheared georeference, as [[gdal.grid]] can read one, is refused with the error *writing ...: a rotated or sheared grid georeference cannot be written yet*. Before, it was written as if it were axis-aligned, with a wrong georeference and without an error. See [[projection]].

## see also
- [[gdal.grid]]
- [[gdalwrite.vect]]