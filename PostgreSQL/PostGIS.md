---
title: PostgreSQL PostGIS
permalink: /PostgreSQL/PostGIS/
---

Data can be read from [PostgreSQL
databases](https://en.wikipedia.org/wiki/PostgreSQL) with the gdal.vect
[StorageManager](/StorageManager "wikilink"). The
[PostGIS](https://en.wikipedia.org/wiki/PostGIS) extension need to be
installed to read vector data.

## example

[`container`](/container "wikilink")` PostGreSQL`
`:  storagename = "PG:host='localhost' port='5432' user='dms' password='dms' dbname='geo'"`
`,  storagetype = "gdal.vect"`
`{`
`    `[`container`](/container "wikilink")` administrative`
`    {`
`        `[`unit`](/unit "wikilink")<uint32>` municipality`
`        :    SqlString  = "SELECT geom, name FROM cbs.munic ORDER BY code"`
`        ,    DialogType = "Map"`
`        ,    DialogData = "geom"`
`        {`
`            `[`attribute`](/attribute "wikilink")<point_rd>` geom (polygon);`
`            `[`attribute`](/attribute "wikilink")<string>`   name;`
`        }        `
`    }`
`}`

The database geo is configured for the container PostgresSQL. The
[StorageName](/StorageName "wikilink") [property](/property "wikilink")
must configure the parameters: *host*, *port*, *user*, *password* and
*dbname*.

Within a subcontainer administrative, a [domain
unit](/domain_unit "wikilink") is configured called municipality. The
attributes geom (the [feature attribute](/feature_attribute "wikilink")
with the [polygon](/polygon "wikilink")
[geometry](/geometry "wikilink")) and the name of the municipality are
read from the database.

In the [SqlString](/SqlString "wikilink")
[property](/property "wikilink") the fields geom and name are selected.
Their source name in the database (FROM clause) is cbs.munic in which
cbs indicates the scheme name and munic the table name in the scheme.

The ORDER BY clause guarantees all municipalities are always read in the
same sequence (ordered by code) from the database.