---
title: Vector data
permalink: /Vector_data/
---

Vector data is data with a one-dimensional [domain
units](/domain_unit "wikilink"), with at least one [feature
attribute](/feature_attribute "wikilink") and one or more other
[attributes](/attribute "wikilink") for the same [domain
unit](/domain_unit "wikilink").

[<File:VectorDomain.png>](/File:VectorDomain.png "wikilink")

A [feature attribute](/feature_attribute "wikilink") can contain one
([point](/point "wikilink") data) or a sequence of elements
([arc](/arc "wikilink")/[polygon](/polygon "wikilink") data) per entry.

The [GeoDMS](/GeoDMS "wikilink") supports:

-   [point](/point "wikilink") point data, the [feature
    attribute](/feature_attribute "wikilink") contains one coordinate
    per entry
-   [arc](/arc "wikilink") arc data, the [feature
    attribute](/feature_attribute "wikilink") contains at least two
    coordinates per entry
-   [polygon](/polygon "wikilink") polygon data, the [feature
    attribute](/feature_attribute "wikilink") contains at least three
    coordinates per entry

It is important to know the [coordinate
system](/coordinate_system "wikilink") of your vector data, as they may
effect the results of functions like [arc
length](/arc_length "wikilink") and [connect
info](/connect_info "wikilink").

## Vector StorageManagers

Vector data in [GeoDMS](/GeoDMS "wikilink") applications is read from
the following formats:

-   [ESRI Shapefile](/ESRI_Shapefile "wikilink")
    ([point](/point "wikilink"), [arc](/arc "wikilink"),
    [polygon](/polygon "wikilink"))
-   [PostgreSQL_PostGIS](/PostgreSQL_PostGIS "wikilink")
    ([point](/point "wikilink"), [arc](/arc "wikilink"),
    [polygon](/polygon "wikilink")), [ODBC](/ODBC "wikilink")
    ([point](/point "wikilink")), or
    [FileGeoDatabase](/FileGeoDatabase "wikilink")
    ([point](/point "wikilink"), [arc](/arc "wikilink"),
    [polygon](/polygon "wikilink"))
-   [ASCII Files](/ASCII_Files "wikilink"):
    [CSV](/csv "wikilink")([point](/point "wikilink")) and
    [XML](/xml "wikilink") ([point](/point "wikilink"),
    [arc](/arc "wikilink"), [polygon](/polygon "wikilink"))

### Gdal.vect StorageManager

[Shapefiles](/ESRI_Shapefile "wikilink"), [CSV](/csv "wikilink") Files
and [PostgreSQL_PostGIS](/PostgreSQL_PostGIS "wikilink") databases can
be read with the [gdal.vect](/gdal.vect "wikilink")
[StorageManager](/StorageManager "wikilink"). This
[StorageManager](/StorageManager "wikilink") also supports also reading
other formats, but they are not tested (yet).

The [gdal.vect](/gdal.vect "wikilink")
[StorageManager](/StorageManager "wikilink") always names the [feature
attribute](/feature_attribute "wikilink") **geometry**.

The [gdal.vect](/gdal.vect "wikilink")
[StorageManager](/StorageManager "wikilink") automatically
[segments](/tile "wikilink") large arrays in
[segments](/tile "wikilink") of maximum 50.000 entries.

### GeoDMS StorageManagers

The [GeoDMS](/GeoDMS "wikilink") also contains other
[StorageManagers](/StorageManager "wikilink") to:

-   Read data from and write to [ESRI
    Shapefiles](/ESRI_Shapefile "wikilink") (point, arc, polygon)
-   Write data to [CSV](/csv "wikilink") Files (point)
-   Read data from [XML](/xml "wikilink") files (point, arc, polygon)
-   Read data from and write to [FSS](/FSS "wikilink") files (point,
    arc, polygon)