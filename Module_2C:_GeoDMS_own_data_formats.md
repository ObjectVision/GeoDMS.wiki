---
title: Module 2C: GeoDMS own data formats
permalink: /Module_2C:_GeoDMS_own_data_formats/
---

__NOTOC__

[<File:Academy.png>](/File:Academy.png "wikilink")
[<File:Save.png>](/File:Save.png "wikilink")

*learning objective: How to configure writing data to the GeoDMS own fss
format in a [GeoDMS](/GeoDMS "wikilink") project*

## introduction

It is also possible to store data in and read data from
[GeoDMS](/GeoDMS "wikilink") specific formats:

-   Small amounts of data can be stored in [configuration
    files](/Configuration_File "wikilink"). In module 1c, we already saw
    how brush colors and labels were stored in configuration files. More
    information on this topic can be found on the [configuration
    file](/Configuration_file "wikilink") page.
-   Large amounts of data can be stored in [FSS](/FSS "wikilink") files,
    see next paragraph.

## FSS

[FSS](/FSS "wikilink") is a fast binary format, that is e.g. used to
store BAG snapshots (with the [BAG Tools](/BAG "wikilink")). More
information on the format van be found on the [FSS](/FSS "wikilink")
page.

An configuration example of reading IC stations in FSS format would look
like this:

`unit`<uint32>` FSS_PointData`
`: `[`StorageName`](/StorageName "wikilink")`     = "%ProjDir%/Data/IC_Stations_2019.fss"`
`, `[`StorageReadOnly`](/StorageReadOnly "wikilink")` = "True"`
`{`
`  `[`attribute`](/attribute "wikilink")<rdc>`    geometry;`
`  `[`attribute`](/attribute "wikilink")<string>` label;`
`}`

The configuration looks similar to reading [ESRI
shapefiles](/ESRI_Shapefile "wikilink"), only the
[StorageType](/StorageType "wikilink") property does not have to be
configured. The extension .fss of the filename makes the
[GeoDMS](/GeoDMS "wikilink") aware the [FSS](/FSS "wikilink")
[StorageManager](/StorageManager "wikilink") need to be used.

*The [GeoDMS](/GeoDMS "wikilink") uses a
[CalcCache](/CalcCache "wikilink") to store calculation results between
sessions. But it cannot check for all data source if they have been
changed between sessions, in particular for databases. Therefore, it
reads data again for each new session.*

*A way to prevent this and therefore speed up repeated calculations, is
to save such data in [FSS](/FSS "wikilink") format.*

------------------------------------------------------------------------

[Go to **previous** module: Module 2B: Storing different data
sources](/Module_2B:_Storing_different_data_sources "wikilink")

[Go to **next** module: Module 3: Doing basic analyses with vector
data](/Module_3:_Doing_basic_analyses_with_vector_data "wikilink")