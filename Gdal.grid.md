gdal.grid is the part of [[GDAL]], used to read [[grid data]]. 

We test and support (options for) the following formats:
- [[GeoTiff]]

A grid [[domain unit]] that is left unbound and read from a gdal.grid storage adopts the source file's native block/strip tiling, so large tiled *or* striped GeoTiffs are read efficiently without retiling. The detected native block size is exposed through the read-only `StorageTileSizeX` / `StorageTileSizeY` [[properties|property]]. See [[GeoDMS Default Tiling]].

A grid domain unit that is the storage holder gets a _GridData_ [[attribute]] when none is configured under it: an attribute over that unit with the value type of the first band of the file, or uint32 for a file of four byte bands, which are read interleaved into one value per cell (see TrueColor in [[GeoTiff]]). A container that is the storage holder gets it in the same way over a grid unit named _GridDomain_ under it. An attribute can also be the storage holder itself:

```
attribute<uint8> landuse (grid): StorageName = "%SourceDataDir%/landuse.tif", StorageType = "gdal.grid";
```

Such an attribute is the grid data. It gets no sub-items, as with the tiff StorageManager (see [[GeoTiff]]), and its [[domain unit]] is mapped onto the raster of the file by their georeferences, as for a _ReadData_ attribute (see [[projection]]).

A georeference with rotation terms, in the file or in its world file, is read with its rotation, applied in the right orientation. Writing such a grid is refused, see [[projection]].

## see also
- [[GeoDMS Default Tiling]]
- [[GDAL Options]]
- [[gdalwrite.grid]]
- [[gdal.vect]]

## files written by older versions

GeoDMS versions before 20.23.1 read a rotated georeference transposed, so a grid with rotation terms got the wrong world coordinates. Results that such a version derived from a rotated grid have to be calculated again.

