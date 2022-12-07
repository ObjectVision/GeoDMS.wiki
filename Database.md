---
title: Database
permalink: /Database/
---

Spatial ([vector](/vector_data "wikilink")) and non spatial data can be
read from different databases with the ODBC and
[gdal.vect](/gdal.vect "wikilink")
[StorageManager](/StorageManager "wikilink").

The [SqlString](/SqlString "wikilink") property can be used to select
the relevant data in a relevant sequence from one or multiple
tables/views/queries.

in [GeoDMS](/GeoDMS "wikilink") projects data is read from the following
databases:

-   [MsAccess](/MsAccess "wikilink")/[MsExcel](/MsExcel "wikilink")
    ([ODBC](/ODBC "wikilink"))
-   [PostgreSQL_PostGIS](/PostgreSQL_PostGIS "wikilink")
    ([gdal.vect](/gdal.vect "wikilink"))
-   [FileGeoDatabase](/FileGeoDatabase "wikilink")
    ([gdal.vect](/gdal.vect "wikilink"))

## issues with databases in GeoDMS applications

1\. If databases are not file-oriented, the timestamp mechanism of the
[CalcCache](/CalcCache "wikilink") cannot determine if primary data is
changed since the last results are calculated. After changing the
primary data, it is therefore advised to always clear the
[CalcCache](/CalcCache "wikilink").

2\. Exchanging data with non file-oriented database (e.g. PostgreSQL)
between partners in projects is often less easy as with files.

3\. The [GeoDMS](/GeoDMS "wikilink") offers functions that are usually
also available in databases (selections, aggregations, joins).

Databases are often also in use for editing data, often using a
transaction mechanism. As the [GeoDMS](/GeoDMS "wikilink") is intended
for attribute/array oriented calculations and not for editing, it does
not use such a mechanism and can perform these calculations often
faster.