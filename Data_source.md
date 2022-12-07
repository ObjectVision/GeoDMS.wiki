---
title: Data source
permalink: /Data_source/
---

The [GeoDMS](/GeoDMS "wikilink") calculates with [memory
arrays](https://en.wikipedia.org/wiki/Array_data_structure). To:

-   [read data](/read_data "wikilink") from and
-   [write data](/write_data "wikilink") to

(external) sources, [StorageManagers](/StorageManager "wikilink") are
used.

## GDAL

Since version 6.045 The [GeoDMS](/GeoDMS "wikilink") includes the
[GDAL](https://en.wikipedia.org/wiki/GDAL) library as a
[StorageManager](/StorageManager "wikilink") collection to read multiple
(spatial) data formats. To write data to and for some specific read
functions, a set of [GeoDMS](/GeoDMS "wikilink") specific
[StorageManagers](/StorageManager "wikilink") can be used.

It is advised to configure source data items in one source data
container, these data items can be referred to from any other location
in the configuration.

Data can also be explicitly exported with the [GeoDMS
GUI](/GeoDMS_GUI "wikilink") to Ascii Grid, Bitmap/Tiff of Ascii Table
or Shape File format with the File \> Export Primary Data menu options.

## CalcCache

Since version 5.49 The [GeoDMS](/GeoDMS "wikilink") uses a
[CalcCache](/CalcCache "wikilink") to store intermediate results for
performance issues and to calculate with large datasets.

## vector, grid and non spatial data

For spatial data a distinction is made in:

-   [Vector data](/Vector_data "wikilink"): [point](/point "wikilink"),
    [arc](/arc "wikilink") or [polygon](/polygon "wikilink") geometriy
    data for [one-dimensional
    domains](/one-dimensional_domain "wikilink")
-   [Grid data](/Grid_data "wikilink"):
    [attributes](/attribute "wikilink") for [two-dimensional
    domains](/two-dimensional_domain "wikilink")

In [GDAL](https://en.wikipedia.org/wiki/GDAL) this same distinction is
used, [gdal.vect](/gdal.vect "wikilink") is used for [vector
data](/vector_data "wikilink"), [gdal.grid](/gdal.grid "wikilink") for
[grid data](/grid_data "wikilink").

Non spatial data can be also partly be read with the gdal.vect
[StorageManager](/StorageManager "wikilink"), but also by some other
[StorageManagers](/StorageManager "wikilink").