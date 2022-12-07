---
title: Module 2B: Storing different data sources
permalink: /Module_2B:_Storing_different_data_sources/
---

__NOTOC__

[<File:Academy.png>](/File:Academy.png "wikilink")
[<File:Save.png>](/File:Save.png "wikilink")

*learning objective: How to configure writing data to a data storage in
a [GeoDMS](/GeoDMS "wikilink") project*

## introduction

With the [GeoDMS](/GeoDMS "wikilink") you can also store/export data in
different storage types.

We are working on implementing [GDAL](https://gdal.org/) also to
store/export data with, resulting in be able to export to many (GIS)
formats. Momentarily data can be exported to [ESRI
Shapefile](/ESRI_Shapefile "wikilink"), [ASCII
Files](/ASCII_Files "wikilink") (like .csv and .xml),
[GeoTiff](/GeoTiff "wikilink") and [ASCII grid](/ASCII_grid "wikilink").

This module focuses on writing to shape files. See the described formats
for how to export/store data in these formats.

## loading

In the example below we will use the configuration for the Corop data
from module 2A. To read the data from an [ESRI
Shapefile](/ESRI_Shapefile "wikilink"), the configurations looks as
follows:

[`unit`](/unit "wikilink")<uint32>` Corop`
`: `[`StorageName`](/StorageName "wikilink")`     = "%ProjDir%/Data/CBS_COROP_2012.shp"`
`, `[`StorageType`](/StorageType "wikilink")`     = "gdal.vect"`
`, `[`StorageReadOnly`](/StorageReadOnly "wikilink")` = "True"`
`{`
`   `[`attribute`](/attribute "wikilink")` `<Geography/rdc>` geometry (polygon);`
`}`

The configured geometry [feature
attribute](/feature_attribute "wikilink") loads a
[polygon](/polygon "wikilink") geometry for each Corop entry.

## storing

Assume we now want to export this data in new shape files. The
configuration for writing the new shape file with the polygon geometry
and the corop label is presented here:

[`unit`](/unit "wikilink")<uint32>` CoropExport := Corop, `[`StorageName`](/StorageName "wikilink")` = "%LocalDataProjDir%/CBS_COROP_2012.dbf"`
`{`
`   `[`attribute`](/attribute "wikilink")` `<Geography/rdc>` geometry (polygon) := Corop/geometry, `[`StorageName`](/StorageName "wikilink")` = "%LocalDataProjDir%/CBS_COROP_2012.shp";`
`   `[`attribute`](/attribute "wikilink")` `<string>`        label              := Corop/statnaam;`
`}`

A new [domain unit](/domain_unit "wikilink"): CoropExport is configured
with as [expression](/expression "wikilink") a direct reference to the
[domain unit](/domain_unit "wikilink") used to read the data (Corop).

In the example it is assumed the data is configured in the same context.
If the Corop unit was e.g. configured in a SourceData container, the
reference would be: SourceData/Corop

The [ESRI Shapefile](/ESRI_Shapefile "wikilink") model consists of a set
of physical files, of which the .shp, .shx and .dbf are essential. With
the [GeoDMS](/GeoDMS "wikilink") the .shp (and .shx index file) is
written separately from the .dbf file, as they use a different
[StorageManager](/StorageManager "wikilink").

In the example you see that the resulting .dbf file is configured for
the CoropExport [unit](/unit "wikilink"). All configured
[subitems](/Subitem "wikilink"), without the geometry, are stored in the
.dbf file (in the example only label).

Results written with the GeoDMS are often written to the
[LocalDataDir](/LocalDataDir "wikilink"), therefore the
*[placeholder](/Folders_and_Placeholders "wikilink"): LocalDataProjDir*
is used in the [StorageName](/StorageName "wikilink") for exporting the
data.

The geometry [attribute](/attribute "wikilink") needs to be stored in
the .shp file. Therefor the [StorageName](/StorageName "wikilink")
property for this [attribute](/attribute "wikilink") is configured to
the almost the same first part of the file name, only now with the
extension: .shp.

An index file (.shx) is also stored if the .shp is written.

## try it yourself!

Use the same example configuration of module 2A (it can be downloaded
[here](https://www.geodms.nl/downloads/GeoDMS_Academy/data_sources.zip)),
you will need from the data subfolder only the ESRI shape file :
*NS_Stations_2019_RD* (points).

Configure reading (already done in module 2A) and writing the shape file
in the configuration file: *exercise.dms* (in the cfg subfolder of your
downloaded project) and use the [GeoDMS GUI](/GeoDMS_GUI "wikilink") to
export the data.

*tip: use the %ProjDir%
[placeholder](/Folders_and_Placeholders "wikilink") in the
[StorageName](/StorageName "wikilink") [property](/property "wikilink")
to refer to the files in the data subfolder.*

First try to figure it out yourself. The configuration with the results
is also available in the downloaded project, just open the *result.dms*
file with the [GeoDMS GUI](/GeoDMS_GUI "wikilink") in the cfg subfolder
of your downloaded project and see container Export.

------------------------------------------------------------------------

[Go to **previous** module: Module 2A: Loading different data
sources](/Module_2A:_Loading_different_data_sources "wikilink")

[Go to **next** module: Module 2C: GeoDMS own data
formats](/Module_2C:_GeoDMS_own_data_formats "wikilink")