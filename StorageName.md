---
title: StorageName
permalink: /StorageName/
---

The StorageName [property](/property "wikilink") needs to refer to the
name of a primary data source (a file or database).

It can be configured to a [domain unit](/domain_unit "wikilink"), a
[data item](/data_item "wikilink") or
[container](/container "wikilink"), based on the
[StorageManager](/StorageManager "wikilink").

Use placeholders in path names, like %SourceDataDir%, to make the
configurations easily transferable to other locations/machines, see
[Folders and Placeholders](/Folders_and_Placeholders "wikilink").

For some [StorageManagers](/StorageManager "wikilink"), the file
extension indicates which [StorageManager](/StorageManager "wikilink")
will be used (.dbf, .shp, .tif). This can be overruled with the
[StorageType](/StorageType "wikilink") property.