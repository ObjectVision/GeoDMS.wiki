Projection information is a set of parameters, defining the relation between a local grid and a [geographical coordinate system](https://en.wikipedia.org/wiki/Geographic_coordinate_system).

For multiple [[grid file formats|grid data]] the projection information is read from the grid files or accompanying [world files](https://en.wikipedia.org/wiki/World_file) (a GeoTiff file for example often has this information stored in a .tfw file in the same folder).

The projection information can also be explicitly configured in the GeoDMS configuration, see: [[geographic grid domain]].

The projection is presented in the [[GeoDMS GUI]] > Detail Pages > General > Projection for the geographic domain unit and all [[attributes|attribute]] with this [[domain unit]].

## contents

Projection information consists of the following set of parameters:

- pixel size in the x-direction in map units, often positive
- pixel size in the y-direction in map units, often negative
- x-coordinate of the center of the upper left pixel
- y-coordinate of the center of the upper left pixel

A world file can also contain rotation information. [[gdal.grid]] applies it. The tiff and bmp StorageManagers refuse it: a rotated GeoTIFF, or a world file with rotation terms, read into a grid domain that takes its georeference from the file stops with an error that names gdal.grid. Reading only the values of such a file, into a domain without a georeference, works.

## writing a grid

The tiff and bmp StorageManagers write a world file beside a grid, and [[gdalwrite.grid]] writes the georeference into the file and into a world file beside it. The first row and column of the domain go into the first row and column of the file, and the georeference says so: it has the cell size of the projection of the domain, with its signs, and its origin is the centre of the first cell of the domain. A grid domain with the usual negative y factor gets a negative y scale. A domain without a projection gets a scale of 1 in both directions, and its origin is the column and row number of its first cell plus one half: a domain that starts at row 3 and column 5 gets the world file `1 0 0 1 5.5 3.5`. GDAL reads such a file with its first row at the smallest y, so a map whose y axis points up shows it upside down. A grid written by the tiff StorageManager or by gdalwrite.grid and read back over a domain that takes its georeference from the file, such as a [[TiledUnit]] of the domain it was written from, gets every cell back in its place.

A grid with a rotated or sheared georeference cannot be written, neither with [[gdalwrite.grid]] nor to the world file that the tiff and bmp StorageManagers write next to a grid: the write stops with the error *writing ...: a rotated or sheared grid georeference cannot be written yet*.

## reading a raster into a domain

An attribute that reads a raster into a [[domain unit]] other than the grid domain of the file, such as a _ReadData_ attribute (see [[GeoTiff]]) or an attribute with a StorageName of its own (see [[gdal.grid]]), is placed on the raster through two georeferences: the one of its domain and the one of the file. GeoDMS expresses the georeference of the file in a coordinate unit: the unit that the [[DialogData]] of the storage holder names, or else the base unit of the projection of the domain. When it finds such a unit, the tiff and bmp StorageManagers need a georeference in the file, from its GeoTIFF tags or from the world file beside it (.tfw, .bmpw); without one the read stops with an error that names the missing world file. DialogData that names no item also stops the read. Each cell of the domain gets the value of the raster cell at the same place, and a cell that lies outside the raster reads as null.

When neither side has a georeference, for instance a domain without one and a storage holder without DialogData, the raster is read cell for cell: the row and column numbers of the domain are taken as the row and column numbers of the file, which start at 0. A domain that starts at row 3 and column 5 thus reads from row 3 and column 5 of the file, which is a way to read a part of a larger raster. It does not read back a grid that was written over that same domain, because the write puts the first cell of the domain in the first cell of the file; read such a grid over a [[TiledUnit]] of the domain, or over a domain that starts at row 0 and column 0. When less than half of the domain lies within the file, the read warns:

*Extent of domain of item ... and storage ... overlap for only ... percent*

When only one side has a georeference, the read takes the row and column numbers of the other side for world coordinates. That is right when the georeference of one side places it on the other side itself, as for a domain made with [[TiledUnit]] from the grid domain. Otherwise it mostly puts the domain beside the raster, so that every cell reads as null, and the read warns, without changing what it reads. That happens in two cases. A domain with a georeference is read under a grid domain that has none, because the grid domain names no coordinate unit with DialogData or has [[SyncMode]] None:

*Domain ... has a georeference and the grid ... of ... has none; the read takes the row and column numbers of that grid for world coordinates*

Or a domain without a georeference is read from a raster that DialogData, on the attribute or on the grid domain above it, gives one:

*The grid of ... has a georeference and domain ... has none; the read takes the row and column numbers of the domain for world coordinates*

## files written by older versions

A version before 20.23.1 writes a grid with a rotated or sheared georeference as if it were axis-aligned, with a wrong georeference and without an error, both with gdalwrite.grid and in the world file next to a tiff or bmp grid. Such a version also reads a rotation differently: the tiff and bmp StorageManagers drop it without a message and place the grid as if it were axis-aligned, and gdal.grid transposes every rotated georeference, so that a rotated grid gets the wrong world coordinates.

A version up to 20.31.0 writes a wrong georeference for a grid domain without a projection, or with a positive y factor or a negative x factor: its origin lies at the last row or column of the domain, with the scale of the domain, both in the world file next to a tiff or bmp grid and with gdalwrite.grid, which puts it one row further still. Read over a domain that takes its georeference from the file, such as a [[TiledUnit]] of the domain it was written from, such a file lies beside that domain: most or all cells read as null, and the read warns that the extents overlap for less than half or not at all. Writing the grid again gives a correct georeference. Read over a domain without a georeference that starts at row 0 and column 0, the values of such a file come back in their place.