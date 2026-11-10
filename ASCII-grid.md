GeoDMS does not support the [ASCII grid](https://en.wikipedia.org/wiki/Esri_grid#ASCII) file format.

Convert ASCII grid files to [[GeoTiff]] files, which are also much faster to read and write, especially for larger grids.

## files written by older versions

GeoDMS versions before 15.0.0 have an ASCII grid storage manager, which reads data from and writes data to ASCII grid files. In those versions it is configured as follows.

### configuration

The number of rows and columns, the [[projection]] information and the no data value of an ASCII grid can be read from the header of the file.

Example, projection information derived from header:

```
unit<uint32> GridDomain: StorageName = "%projdir%/data/testgrid.asc"
{
   attribute<uint32> GridData;
}
```

The subitem GridData is the attribute with the data from the ASCII grid file.

The [[grid domain]] can also be explicitly configured. With an explicitly configured GridDomain, the configuration of the ASCII grid file would be:

```attribute<uint32> GridData (GridDomain): StorageName = "%projdir%/data/testgrid.asc";```
