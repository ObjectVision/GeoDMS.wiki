---
title: Export
permalink: /Export/
---

## introduction

With the [GeoDMS](/GeoDMS "wikilink") data can be exported to multiple
formats. This applies both to source data as well as calculated results.

Three types of exports are distinguished:

-   Export primary data to the clipboard
-   Export primary data to files
-   [Export viewports](/Export_viewports "wikilink")

## clipboard

The table view can be used to export data to the clipboard with the
following tools:

[link=Special:FilePath/Copy_text.png](/File:Copy_text.png "wikilink")
copies the (selected) data from the table to the clipboard, string [data
items](/data_item "wikilink") are quoted and a semicolon is used as
delimiter between the [data items](/data_item "wikilink").

[link=Special:FilePath/Copy_picture.png](/File:Copy_picture.png "wikilink")
copies the visible contents of the active table as picture to the
clipboard

More information on how to use the table view can be found in chapter 8
of the [User Guide](/User_Guide "wikilink").

## primary data to files

Primary data can be exported to files in two ways:

1\) By configuring a [StorageManager](/StorageManager "wikilink") to
[data items](/data_item "wikilink") referring to calculation results,
see topic: [Data source](/Data_source "wikilink")

2\) By using the [GUI](/GeoDMS_GUI "wikilink") (see paragraph 15.3 of
the [User Guide](/User_Guide "wikilink")). In the tree view a pop up
menu option is available for each [data item](/data_item "wikilink") to
export primary data to the following formats:

-   Bitmap (\*.TIF or \*.BMP) (for [data items](/data_item "wikilink")
    with a [grid domain](/Grid_Domain "wikilink"))). The option exports
    data to (default and advised) [tif
    format](https://nl.wikipedia.org/wiki/Tagged_image_file_format) and
    optional [bmp](https://en.wikipedia.org/wiki/BMP_file_format)
    format.
-   Table (\*.DBF with .shp and .shx where possible). This option
    exports data to [dbf format](https://en.wikipedia.org/wiki/DBase).
    If the [data item](/data_item "wikilink") has as [domain
    unit](/domain_unit "wikilink") a [vector
    domain](/vector_data "wikilink"), the
    [geometry](/geometry "wikilink") is also exported to .shp/.shx
    format resulting in an
    [ShapeFile](https://nl.wikipedia.org/wiki/Shapefile).
-   [Ascii grid](/ASCII_grid "wikilink") (for [data
    items](/data_item "wikilink") with a [grid
    domain](/Grid_Domain "wikilink")). The option exports data to [Ascii
    grid](https://web.archive.org/web/20150128024528/http://docs.codehaus.org/display/GEOTOOLS/ArcInfo+ASCII+Grid+format)
    format.
-   [CSV](/Csv "wikilink") table for all [data
    items](/data_item "wikilink"). This option exports data to a
    [csv](https://en.wikipedia.org/wiki/Comma-separated_values) file
    with string fields quoted and a semicolon delimiter between all
    fields.