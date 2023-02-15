A grid is a two-dimensional data structure, representing a rectangular. 
A grid contains cells, defined by a row and a column number.

For images/pictures (think e.g. of bitmaps or png files) usually only local row and column numbers are relevant.

In a [GIS](https://en.wikipedia.org/wiki/Geographic_information_system) environment, a grid often represents a part of the world. 
[[Projection information|projection]] is needed on how to relate grid rows and columns to world coordinates, see paragraph: Geographic grids.

In the GeoDMS a grid is defined by a [[grid domain]]. Attributes with characteristics for the cells of the grid are called [[grid data]]. 

## grid functions

Most [[functions|operators and functions]] in the GeoDMS work on [[data items|data item]] of one (table) of two (grid) dimensional domains.

There is group of functions that explicitly use the two-dimensional structure of data in grids, for instance to calculate nearby relations. This group is called [[grid functions]].




## geographic grids

The GeoDMS can calculate with and visualize [[geographic|geography]] grid data.

To combine grids with other grid or vector data, they need refer to the same [geographical coordinate system](https://en.wikipedia.org/wiki/Geographic_coordinate_system).

Grid data is related to a [geographical coordinate system](https://en.wikipedia.org/wiki/Geographic_coordinate_system) by  it's domain_unit (grid domain). This grid domain therefore needs to be aware of:

-   the unit of the geographical coordinate system
-   the projection information on how to interpret the relation of the grid domain (local coordinates) with the geographical coordinate system.

The following picture shows the relevant parameters of the [[projection]] information:

[[images/Grid_domain.png]]

This projection information need to be configured as [[expression]] of the geographic grid domain unit. The parameters needed for this relation are (example values from grid domain in the RuimteScanner):

-   pixel size in the x-direction in map units: 100
-   pixel size in the y-direction in map units: -100
-   x-coordinate of the center of the upper left pixel: 10.000
-   y-coordinate of the center of the upper left pixel: 625.000

See [[Configuration examples]] grid for more information on how to relate grids with other projections or vector data to a grid domain and vice versa.

## topics

1.  [[Grid Domain]]
2.  [[Grid Data]]
3.  [[Base Grid]]