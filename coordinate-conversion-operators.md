Back to [[Geometric functions]]

----

Coordinate conversion operators transform [[point]] geometries between different coordinate reference systems (CRS). These operators are implemented as [[geodetic templates]] and are available for use in any GeoDMS configuration. For a general overview of coordinate systems in GeoDMS, see [[coordinate system]].

The operators listed here focus on conversions between the Dutch national grid (RD New / EPSG:28992) and geographic coordinate systems. For more complex or general CRS transformations, consider using [[GDAL]] directly.

* [[RD2LatLongWgs84]] - *converts point coordinates from RD New (Dutch national grid) to WGS 84 geographic (latitude/longitude)*
* [[LatLongWgs842RD]] - *converts point coordinates from WGS 84 geographic (latitude/longitude) to RD New*
* [[RD2LatLongGE]] - *converts point coordinates from RD New to the geographic system used by Google Earth (also WGS 84 based)*
* [[RD2LatLongEd50]] - *converts point coordinates from RD New to ED50 geographic (latitude/longitude)*
* [[RD2LatLong]] - *converts point coordinates from RD New to a generic LatLong system*

