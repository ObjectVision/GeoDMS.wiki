## Versions

Since version 6.045 The GeoDMS includes the [GDAL](https://en.wikipedia.org/wiki/GDAL) library as a [[StorageManager]] collection to read multiple (spatial) data formats.

Since version 7.400, GeoDMS uses GDAL 3 (regular updates, with [Microsoft's vcpkg package manager](https://vcpkg.io/en/packages.html)). Data can now both be read as well as written to with GDAL.   

## GDAL in the GeoDMS

In the GeoDMS the following GDAL StorageManagers are in use:

- [[gdal.vect]] to read [[vector data]] and non-spatial data
- [[gdal.grid]] to read [[grid data]]
- [[gdalwrite.vect]] to write vector data and non-spatial data
- [[gdalwrite.grid]] to write grid data

## formats

GDAL provides
lists of available [raster drivers](https://gdal.org/drivers/raster/) and [vector drivers](https://gdal.org/drivers/vector/). The driver that GDAL uses and the open and read options can be specified by the user or the user can rely on default behavior.