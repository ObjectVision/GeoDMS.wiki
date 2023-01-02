---
title: Grid Domain
permalink: /Grid_Domain/
---

## definition

A [grid](/Grid "wikilink") domain is a two-dimensional domain, each cell
is defined by a row and a column number.

In the GeoDMS this means the [value type](/value_type "wikilink") of the
[domain](/domain_unit "wikilink") is of type Point.

Grid domains in the [GeoDMS](/GeoDMS "wikilink") are often used to
describe a part of the world, called geographic grid domains.

## geographic grid domains

Each geographic [grid](/Grid "wikilink") domain is defined by it's
[coordinate system](/How_to_configure_a_coordinate_system "wikilink"),
it's [projection](/projection "wikilink") information and (as each other
[domain unit](/domain_unit "wikilink")) it's
[cardinality](/cardinality "wikilink").

The [GeoDMS](/GeoDMS "wikilink") supports two ways of configuring
geographic grid domain units:

## projection and cardinility read from data source

The [projection](/projection "wikilink") information and
[cardinality](/cardinality "wikilink") of the geographical domain unit
can be read from a data source with a [GeoDMS](/GeoDMS "wikilink")
[StorageManager](/StorageManager "wikilink"), see for example GeoTiff
data.The relation towards the [unit](/unit "wikilink") for the
coordinate system is in these cases configured with the DialogData
property.

This way of configuring is easier and less error-prone as the explicit
configuration with [GeoDMS](/GeoDMS "wikilink") functions (2). Therefore
it is advised (and used) for most geographical domain units.

## explicit configuration with GeoDMS functions

In two cases it is needed to configure the projection information and
[cardinality](/cardinality "wikilink") explicitly (2):

1.  if another geographic domain unit is needed as for which the data is
    stored in the data source, a selection that can be read from a Tiff
    sources with a ReadData attribute.
2.  if a fixed domain is needed and the source files need to be checked
    if their projection information and
    [cardinality](/cardinality "wikilink") corresponds with this
    configured domain.

The following example presents the configuration of a geographic domain
unit: rdc_100m.

*Example (default order of Y,X in point functions, see [XY
order](/XY_order "wikilink")):*

[`unit`](/unit "wikilink")<fpoint>` rdc_meter: Range = "[{300000, 0}, {625000, 280000})"; `

[`parameter`](/parameter "wikilink")<rdc_meter>` TopLeftCoord :=  point(float32(625000), float32(10000), rdc_meter);`

[`parameter`](/parameter "wikilink")<int16>` nrofrows  := int16(3250);`
[`parameter`](/parameter "wikilink")<int16>` nrofcols := int16(2700);`

[`unit`](/unit "wikilink")<spoint>` rdc_100m`
`:=  range(`
`      gridset(`
`         rdc_meter`
`        ,point(float32(-100), float32(100), rdc_meter)`
`        ,TopLeftCoord`
`        ,spoint`
`      )`
`      ,point(int16(0), int16(0))`
`      ,point(nrofrows, nrofcols)`
`   )`
`,  Descr = "rdCoords/100m van NW naar SE (3250 rows, 2700 cols)";`

-   The rdc_meter [unit](/unit "wikilink") defines the
    [unit](/unit "wikilink") for the [coordinate
    system](/How_to_configure_a_coordinate_system "wikilink"), in this
    example RDC coordinates
-   The TopLeftCoord [parameter](/parameter "wikilink") defines the
    coordinate of the TopLeft cell, the origin of the grid in world
    coordinates.
-   The [expression](/expression "wikilink") of the geographic grid
    domain unit rdc_100m configures the [relation](/relation "wikilink")
    from the grid coordinates towards the rdc_meter coordinates. The
    [expression](/expression "wikilink") consists of two components:

1.  a [range](/range "wikilink") function resulting in a range of
    rdc_meter coordinates. The range function has three
    [arguments](/argument "wikilink"):
    1.  the result of the configured [gridset](/gridset "wikilink")
        function.
    2.  the origin coordinate of the grid, expressed in the local grid
        coordinates.
    3.  the number of columns and number of rows, expressed in the
        [values type](/Value_Type "wikilink") of the local grid
        coordinates.
2.  a [gridset](/gridset "wikilink") function, defining the relation.
    This function has four arguments
    1.  the unit of the coordinate system, in this example rdc_meter.
    2.  the gridsize, in this case 100 meter in both X and Y directions.
        The gridsize in both directions is configured with a point
        function in the values typeof the rdc_meter coordinates.
        1.  In X direction, the coordinate values are increasing so a
            positive value of 100 is configured in this direction.
        2.  In Y direction, the coordinates values are decreasing so a
            negative value of -100 is configured in this direction.
    3.  the LeftTop(origin) coordinate in in the [values
        type](/Value_Type "wikilink") of the rdc_meter.
    4.  the [values type](/Value_Type "wikilink") of the resulting
        gridset, in this case spoint.

Each [attribute](/attribute "wikilink") configured with this rdc_100m
unit as [domain unit](/domain_unit "wikilink") should always have 3,250
rows and 2,700 columns.