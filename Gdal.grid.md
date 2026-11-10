gdal.grid is the part of [[GDAL]], used to read [[grid data]]. 

We test and support (options for) the following formats:
- [[GeoTiff]]

A grid [[domain unit]] that is left unbound and read from a gdal.grid storage adopts the source file's native block/strip tiling, so large tiled *or* striped GeoTiffs are read efficiently without retiling. The detected native block size is exposed through the read-only `StorageTileSizeX` / `StorageTileSizeY` [[properties|property]]. See [[GeoDMS Default Tiling]].

A georeference with rotation terms, in the file or in its world file, is read with its rotation, applied in the right orientation. Writing such a grid is refused, see [[projection]].

## see also
- [[GeoDMS Default Tiling]]
- [[gdalwrite.grid]]
- [[gdal.vect]]

## files written by older versions

GeoDMS versions before 20.23.1 read a rotated georeference transposed, so a grid with rotation terms got the wrong world coordinates. Results that such a version derived from a rotated grid have to be calculated again.

