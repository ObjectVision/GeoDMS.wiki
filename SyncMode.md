---
title: SyncMode
permalink: /SyncMode/
---

The SyncMode [property](/property "wikilink") is used to indicate which
tables, views/queries and which [attributes](/attribute "wikilink") of
these tables, views/queries or files need to be read from a database or
file. The property has three possible values:

-   **AllTables** (for databases only): All tables and views/queries
    from the database will be read. Default values and [domain
    units](/domain_unit "wikilink") will be used for non configured
    tables/views and [attributes](/attribute "wikilink"). The option is
    mainly useful for a quick overview of a whole database. If
    [attributes](/attribute "wikilink") will be used in calculations, it
    is advised to configure these attributes explicitly to use more
    meaningful [values](/values_unit "wikilink") and [domain
    units](/domain_unit "wikilink").
-   **Attr** (default value): Only the tables and views/queries that are
    configured are read from the database. From these tables all
    [attributes](/attribute "wikilink") are read, also not configured
    [attributes](/attribute "wikilink").
-   **None**: Only the configured [attributes](/attribute "wikilink")
    are read from the database.

The default value for this [property](/property "wikilink") is: **Attr**