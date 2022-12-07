---
title: StorageType
permalink: /StorageType/
---

The StorageType property determines which
[StorageManager](/StorageManager "wikilink") is used.

For some [StorageManagers](/StorageManager "wikilink") the default
StorageType is derived from the extension of the filename, configured as
[StorageName](/StorageName "wikilink").

When the [StorageManager](/StorageManager "wikilink") cannot be derived
from the [StorageName](/StorageName "wikilink") or is different from its
default, you need to configure it.

List of available types:

-   for raster data: "gdal.grid", "TIF", "BMP",
-   for feature layers, tables and layer sets: "gdal.vect", "Shp", "DBF"
-   for direct mapping of GeoDMS data: "fss", "cfs"
-   for value \<-> file storage: "str", "strfiles".