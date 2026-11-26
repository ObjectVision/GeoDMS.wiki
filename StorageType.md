The StorageType property determines which [[StorageManager]] is used.

For some StorageManagers the default StorageType is derived from the extension of the filename, configured as [[StorageName]].

When the StorageManager cannot be derived from the StorageName or is different from its default, you need to configure it.

The .shp and .tif extensions default to [[gdal.vect]] and [[gdal.grid]], not to the GeoDMS specific storage managers. Both of those are read-only, so a configuration that writes to a .shp or a .tif on its extension alone stops with _Item has both a Calculation Rule and a read-only storage spec_. To write, configure the StorageType explicitly: "shp" or "tif" for the GeoDMS specific storage manager, "gdalwrite.vect" or "gdalwrite.grid" for GDAL. See [[ESRI Shapefile]] for the shapefile case.

List of available types:
-   for raster data: "gdal.grid", "TIF", "BMP",
-   for feature layers, tables and layer sets: "gdal.vect", "Shp", "DBF"
-   for direct mapping of GeoDMS data: "fss", "cfs"
-   for value <-> file storage: "str", "strfiles".
-   to store data using GDAL: "gdalwrite.grid", "gdalwrite.vect"