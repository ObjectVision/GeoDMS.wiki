The Boost Geometry library is used, next to the [[Boost Polygon]] library, for geometric functions (functions with the *bg_* prefix).

To work with functions from the [[Boost Polygon]] library, coordinates need to be cast to integer coordinates.
This is not necessary for the Boost Geometry library, which also supports floating point coordinates.

Several *bg_* operators were succeeded by equivalents from the [[geos|Geos]] library (functions with the *geos_* prefix), which also works on floating point coordinates and is recommended for most polygon operations.