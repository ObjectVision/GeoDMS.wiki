---
title: Grid data
permalink: /Grid_data/
---

Grid data are numeric or boolean one-dimensional attributes for a
two-dimensional [domain unit](/domain_unit "wikilink"). In
[GeoDMS](/GeoDMS "wikilink") applications, grid data is often spatial,
meaning they describe a rectangle of the earth surface.

The spatial reference of grid data is derived from the
[projection](/projection "wikilink") information of the [domain
unit](/domain_unit "wikilink").

Grid data in [GeoDMS](/GeoDMS "wikilink") projects can be read from the
following formats:

-   [GeoTiff](/GeoTiff "wikilink") format (advised format)
-   BMP (undocumented)
-   [ASCII Grid](/ASCII_grid "wikilink")
-   [Arc Info Binary Grid](/Arc_Info_Binary_Grid "wikilink")

## Gdal.grid StorageManager

[GeoTiff](/GeoTiff "wikilink") and [Arc Info Binary
Grid](/Arc_Info_Binary_Grid "wikilink") files can be read with the
gdal.grid [StorageManager](/StorageManager "wikilink"). This
[StorageManager](/StorageManager "wikilink") also supports reading other
formats. These other formats are not tested (yet).

## GeoDMS Specific StorageManager

The GeoDMS also contains other StorageManagers to:

-   Read data from and write to [GeoTiff](/GeoTiff "wikilink") files.
-   Read data from and write to BMP files (undocumented).
-   Read data from and write to [ASCII Grid](/ASCII_grid "wikilink")
    files.
-   Read data from and write to [FSS](/FSS "wikilink") files.