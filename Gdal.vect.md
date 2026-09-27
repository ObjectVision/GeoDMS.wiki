gdal.vect is the part of [[GDAL]], used to read [[vector data]] and non-spatial data. 

We test and support (options for) the following formats:
- [[csv]]
- [[dbf]]  
- [[ESRI shapefile]] (point, arc, poly)
- [[geopackage]] 
- [[FileGeoDatabase]]
- GeoJSON 
- gml
- [[pbf (OSM)]]

## reading

**Since GeoDMS 20.20.0** a table is read as one operator application (`storage_read_table`): the layer is opened for the attributes that are requested and no others, an [[IntegrityCheck]] on the table unit guards every attribute read from it, and [[SyncMode]] still adds the columns of the layer as attributes without reading them. See [[StorageManager]].

**Since GeoDMS 20.22.0** a [[feature attribute]] with [[composition type|composition]] multipoint can be read from a layer that holds other geometry types as well, such as a GeoJSON file, a csv with a WKT column or a generic PostGIS geometry column. Each feature then gives the vertices of its own geometry as stored: a point its point, a line its vertices, a polygon the vertices of its rings including each closing vertex, a curve those of its linear approximation, and a collection those of its members. Before, a line or polygon in such a layer was taken for a multipoint, which crashed the application or produced garbage.

## see also
- [[gdalwrite.vect]]
- [[gdal.grid]]

