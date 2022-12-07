---
title: PostgreSQL PostGis
permalink: /PostgreSQL/PostGis/
---

## Database: PostgreSQL/PostGIS

Data can be read from
[PostgreSQL](https://en.wikipedia.org/wiki/PostgreSQL) databases with
the [gdal.vect](/gdal.vect "wikilink")
[StorageManager](/StorageManager "wikilink"). The
[PostGIS](https://en.wikipedia.org/wiki/PostGIS) extension need to be
installed to read vector data.

Example:

[`container`](/container "wikilink")` PostGreSQL`
` :  `[`StorageName`](/StorageName "wikilink")` = "PG:host='localhost' port='5432' user='dms' password='dms' dbname='geo'"`
` ,  `[`StorageType`](/StorageType "wikilink")`   = "gdal.vect"`
` {`
`    `[`container`](/container "wikilink")` administrative`
`    {`
`        `[`unit`](/unit "wikilink")<uint32>` municipality: `[`SqlString`](/SqlString "wikilink")` = "SELECT geom, name FROM cbs.munic ORDER BY code"`
`        {`
`            `[`attribute`](/attribute "wikilink")<point_rd>` geom (polygon);`
`            `[`attribute`](/attribute "wikilink")<string>`   name;`
`        }        `
`    }`
`}`

The database geo is configured to the container PostgresSQL. The
[StorageName](/StorageName "wikilink") must configure the parameters:
host, port, user, password and dbname.

Within a subcontainer administrative, a [domain
unit](/domain_unit "wikilink") is configured called municipality.

The [attributes](/attribute "wikilink") geom (the feature
[attribute](/attribute "wikilink") with the polygon geometry) and the
name of the municipality are read from the database.

In the [SqlString](/SqlString "wikilink") property the fields geom and
name are selected. Their source name in the database (FROM clause) is
cbs.munic in which cbs indicates the scheme name and munic the table
name in the scheme. The ORDER BY clause guarantees all municipalities
are always read in the same sequence (ordered by code) from the
database.