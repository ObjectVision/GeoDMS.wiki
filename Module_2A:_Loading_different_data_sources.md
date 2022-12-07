---
title: Module 2A: Loading different data sources
permalink: /Module_2A:_Loading_different_data_sources/
---

__NOTOC__

[<File:Academy.png>](/File:Academy.png "wikilink")
[<File:Open-file-folder.png>](/File:Open-file-folder.png "wikilink")

*learning objective: How to configure reading data from data sources in
a [GeoDMS](/GeoDMS "wikilink") project*

## sourceData

It is a good convention to configure [data
sources](/Data_source "wikilink") in a SourceData section of your
configuration. This results in a natural division between the original
data and the calculated data/results.

For many data formats we use [GDAL](https://gdal.org/) for reading, GDAL
supports many formats, in this academy we will only describe the most
used formats.

## different data types

As relevant distinction in the data used can be made between:

-   spatial data (data describing coordinates on the world or attributes
    directly related to these coordinates)
-   non-spatial data

We will start with describing how to load/read the non-spatial data.

## non spatial data

Probably the most used non spatial [data
source](/data_source "wikilink") in [GeoDMS](/GeoDMS "wikilink")
projects is the .csv file.

The [GDAL](https://gdal.org/)
[StorageManager](/StorageManager "wikilink") (a software component used
to read/write data from a source) is used for many formats, including
.csv files.

Assume we have a .[csv](/csv "wikilink") file with three attributes:
*municipalityname*, *municipalitycode* and *nrinhabitants*.

Configuring such a file look as follows:

`unit`<uint32>` municipality `
`:   `[`StorageName`](/StorageName "wikilink")`     = "%ProjDir%/Data/municipality.csv"`
`,   `[`StorageType`](/StorageType "wikilink")`     = "gdal.vect"`
`,   `[`StorageReadOnly`](/StorageReadOnly "wikilink")` = "True"`
`{`
`    `[`attribute`](/attribute "wikilink")<nr_inh>` nr_inhabitants := nrinhabitants[nr_inh];`
`}`

-   The [StorageName](/StorageName "wikilink") property refers to the
    file read.
-   The [StorageType](/StorageType "wikilink") property informs the
    [GeoDMS](/GeoDMS "wikilink") we will use the gdal.vect (part of
    [GDAL](https://gdal.org))
    [StorageManager](/StorageManager "wikilink").
-   With the [StorageReadOnly](/StorageReadOnly "wikilink") property is
    configured that the data is meant to be read only, so only as a
    source to read data from.

By default all *[attributes](/Attribute "wikilink")* are read from the
.csv file with the default [Value Type](/Value_Type "wikilink"):
[string](/string "wikilink") as [values unit](/values_unit "wikilink").
For *municipalityname* and *municipalitycode* this is fine.

For *nrinhabitants* a numeric [values unit](/values_unit "wikilink")
with [metric](/metric "wikilink") is preferred, so we configure
explicitly nr_inhabitants with as [values
unit:](/values_unit "wikilink") nr_inh.

Other non spatial data is read from other table formats like:
[.dbf](/dbf "wikilink"), .[xdb,](/Xdb_StorageManager "wikilink")
.[xml](/xml "wikilink") or other ascii formats like .asc or .txt.

## spatial data

Spatial data is also read from files/databases. For spatial data an
important distinction is made between:

-   [Vector data](/Vector_data "wikilink")
-   [Grid Data](/Grid_Data "wikilink")

### vector data

The essence of [vector data](/vector_data "wikilink") is that world
coordinates are configured in an [attribute](/attribute "wikilink") of a
vector [domain unit](/domain_unit "wikilink"), for which usually also
other [attributes](/Attribute "wikilink") are configured or related to.

In the [GeoDMS](/GeoDMS "wikilink") we call the attributes with the
coordinates the [feature attribute](/feature_attribute "wikilink").

[Vector data](/Vector_data "wikilink") is often read from [ESRI
Shapefiles](/ESRI_Shapefile "wikilink"). The following example shows how
a point vector data is configured:

`unit`<uint32>` PC4: `[`StorageName`](/StorageName "wikilink")` = "%ProjDir%/Data/pc4.shp" `
`, `[`StorageType`](/StorageType "wikilink")`     = "gdal.vect" `
`, `[`StorageReadOnly`](/StorageReadOnly "wikilink")` = "True" `
`{ `
`   `[`attribute`](/attribute "wikilink")<rdc>` geometry; `
`}`

The [StorageName](/StorageName "wikilink"),
[StorageType](/StorageType "wikilink"),
[StorageReadOnly](/StorageReadOnly "wikilink") properties are configured
in a similar way as in the example with .csv data.

The [feature attribute](/feature_attribute "wikilink") in this example
is the configured attribute geometry. We advice to name his attribute
geometry. The [GeoDMS](/GeoDMS "wikilink") is then informed this
attribute can be used for mapping the data.

It is also possible to use another name, but then de DialogData poperty
must be configured to 'map' and the DialogType to the name you have
chosen.

As a [feature attribute](/feature_attribute "wikilink") contains
coordinates (X and Y), the [value type](/Value_Type "wikilink") of the
[values unit](/values_unit "wikilink") need to two dimensional
(PointGroup). In this example the values unit is rdc, the default
coordinate system of the Netherlands (RD New, EPSG:28992).

See [How to configure a coordinate
system](/How_to_configure_a_coordinate_system "wikilink") for more
information on [coordinate system](/coordinate_system "wikilink") units.

In this example the geometry contains points, one rdc coordinate for
each entry in the [domain unit](/domain_unit "wikilink"). If your
shapefiles contains [arc](/arc "wikilink") or
[polygon](/polygon "wikilink") data, this means it contains sequences of
coordinates.

In the [GeoDMS](/GeoDMS "wikilink"), the configuration is similar, with
as only exception how the [feature
attribute](/feature_attribute "wikilink") is configured:

for arc data:

[`attribute`](/attribute "wikilink")<rdc>` geometry (arc) ;`

and for polygon data:

[`attribute`](/attribute "wikilink")<rdc>` geometry (poly) ;`

Between the () brackets the [composition](/composition "wikilink") type
need to configured.

[Vector data](/Vector_data "wikilink") can also be read from other [data
sources](/Data_source "wikilink") like a
[FileGeoDatabase](/FileGeoDatabase "wikilink").

### grid data

In [Vector data](/Vector_data "wikilink") the [feature
attribute](/feature_attribute "wikilink") contains coordinates, in [Grid
data](/Grid_Data "wikilink") the [domain unit](/domain_unit "wikilink")
itself is always two dimensional. This means each element of an
attribute of a [grid domain](/Grid_Domain "wikilink") describes a cell
with a row and a column number.

These row and column numbers of a cell are based on the [value
type](/value_type "wikilink"), in this case
[ipoint](/ipoint "wikilink"), usually starting with 0 and in increasing
order and are called the local coordinates.

To use grid data in a GIS, we need to refer this local coordinates to
locations on the earth. P[rojection](/projection "wikilink") information
is used for this purpose.

Most grid data in [GeoDMS](/GeoDMS "wikilink") projects is read from
[(Geo)Tiff](/GeoTiff "wikilink") files. See the following examples:

`unit`<ipoint>` bodemgebruik2015`
`: `[`StorageName`](/StorageName "wikilink")`     = "%ProjDir%/Data/bbg2015_100m_10k.tif"`
`, `[`StorageType`](/StorageType "wikilink")`     = "gdal.grid"  `
`, `[`StorageReadOnly`](/StorageReadOnly "wikilink")` = "true"  `
`, `[`DialogData`](/DialogData "wikilink")`      = "rdc_base"`
`{  `
`   attribute`<uint8>` GridData;`
`}  `

`unit`<ipoint>` bodemgebruik2015`
`: `[`StorageName`](/StorageName "wikilink")`     = "%ProjDir%/Data/bbg2015_100m_10k.tif"`
`, `[`StorageType`](/StorageType "wikilink")`     = "gdal.grid"  `
`, `[`StorageReadOnly`](/StorageReadOnly "wikilink")` = "true"  `
`, `[`DialogData`](/DialogData "wikilink")`      = "rdc_base"`
`{  `
`   attribute`<uint8>` GridData (NL_grid/domain); `
`}  `

In both examples, the bodemgebruik2015 [domain
unit](/domain_unit "wikilink") is a two dimensional (ipoint) domain. The
number of cells is derived from the bbg2015_100m_10k.tif file.

The [StorageName](/StorageName "wikilink") and
[StorageReadOnly](/StorageReadOnly "wikilink") propeties are configured
in a similar manner as with the .csv data. The
[StorageType](/StorageType "wikilink") property is configured to a
different [StorageManager](/StorageManager "wikilink"): gdal.grid.

The [projection](/projection "wikilink") information, needed to know the
location of the grid in the [coordinate
system](/coordinate_system "wikilink") of your project, is for tiff read
stored in the tiff file itself or in a separate .tfw file. The
combination of the tiff with this [projection](/projection "wikilink")
information is also called a GeoTiff.

The [DialogData](/DialogData "wikilink") = "rdc_base" configuration line
is necessary to inform the [GeoDMS](/GeoDMS "wikilink") on [the
coordinate system
unit](/How_to_configure_a_coordinate_system "wikilink"), in order to
interpret the [projection](/projection "wikilink") information.

The GridData attribute refers to the actual data in the tiff file. The
difference between both examples is the configuration of the [domain
unit](/domain_unit "wikilink") of this attribute:

1.  In the first example no [domain unit](/domain_unit "wikilink") is
    explicitly configured, the [parent item](/parent_item "wikilink")
    bodemgebruik2015 is used as [domain unit.](/DomainUnit "wikilink")
    The number of cells are based on the .tiff file and the
    [Projection](/Projection "wikilink") information is used to
    translate the local coordinates to the [coordinate
    system](/coordinate_system "wikilink") of your project.
2.  In the second example a domain unit is configured. A grid domain can
    be configured explicitly in the [GeoDMS](/GeoDMS "wikilink") syntax,
    see e.g. [Grid Domain](/Grid_Domain "wikilink") >\> explicit
    configuration with GeoDMS functions. If attributes are configured
    for the same [domain](/Domain_unit "wikilink") it is easier to
    combine them in calculations.

Grid data can also be read from other data sources like an [ASCII
grid](/ASCII_grid "wikilink").

## try it yourself!

Download the project
[here](https://www.geodms.nl/downloads/GeoDMS_Academy/data_sources.zip)
and unzip the downloaded project file to a projDir like
C:/prj/GeoDMSAcadamy. In the data subfolder of this projDir you will
find:

-   a .csv file : *gemeente.csv*
-   three shape files: *NS_Stations_2019_RD* (points),
    *OSM_Motorways_NL* (arcs), *CBS_COROP_2012* (polygons)
-   a GeoTiff: *bbg2015_100m_10k.tif*.

Configure all these files in the configuration file: *exercise.dms* (in
the cfg subfolder of your downloaded project) and use the [GeoDMS
GUI](/GeoDMS_GUI "wikilink") to make a table of the csv data and maps
for the vector and grid data.

*tip: use the %ProjDir%
[placeholder](/Folders_and_Placeholders "wikilink") in the
[StorageName](/StorageName "wikilink") [property](/property "wikilink")
to refer to the files in the data subfolder.*

First try to figure it out yourself. The configuration with the results
is also available in the downloaded project, just open the *result.dms*
file with the [GeoDMS GUI](/GeoDMS_GUI "wikilink") in the cfg subfolder
of your downloaded project and see container SourceData.

------------------------------------------------------------------------

[Go to **previous** module: Module 2: Loading and storing data
sources](/Module_2:_Loading_and_storing_data_sources "wikilink")

[Go to **next** module: Module 2B: Storing different data
sources](/Module_2B:_Storing_different_data_sources "wikilink")