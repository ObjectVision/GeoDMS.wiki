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

A grid with a rotated or sheared georeference cannot be written, neither with [[gdalwrite.grid]] nor to the world file that the tiff and bmp StorageManagers write next to a grid: the write stops with the error *writing ...: a rotated or sheared grid georeference cannot be written yet*.

## files written by older versions

A version before 20.23.1 writes a grid with a rotated or sheared georeference as if it were axis-aligned, with a wrong georeference and without an error, both with gdalwrite.grid and in the world file next to a tiff or bmp grid. Such a version also reads a rotation differently: the tiff and bmp StorageManagers drop it without a message and place the grid as if it were axis-aligned, and gdal.grid transposes every rotated georeference, so that a rotated grid gets the wrong world coordinates.