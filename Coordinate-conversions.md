Coordinates in the GeoDMS can be converted between and within [[coordinate systems|coordinate system]]. This can be useful if:
- your source data uses different coordinates than your project
- you want to convert vector data to grids or vice versa 
- your coordinates need to be converted to integer coordinates for polygon operations
- you want to [simplify your geometry](https://strk.kbt.io/blog/2012/04/13/simplifying-a-map-layer-using-postgis-topology/)

## between different coordinate systems

There are two options to convert [[vector data]] between different coordinate systems:
1. [geometric functions](https://github.com/ObjectVision/GeoDMS/wiki/Geometric-functions#conversion) are available to convert e.g. [Rijksdriehoekcoördinaten](https://nl.wikipedia.org/wiki/Rijksdriehoeksco%C3%B6rdinaten) to LatLongWgs84 coordinates. 
2. Use configured [EPSG codes](https://en.wikipedia.org/wiki/EPSG_Geodetic_Parameter_Dataset):

```
unit<upoint> rdc_base   : SpatialReference = "EPSG:28992";
unit<dpoint> wgs84_base : SpatialReference = "EPSG:4326";

parameter<rdc_base>    rdc_point   := point_yx(390390, 111612, rdc_base);
parameter<wgs84_base> wgs84_point := convert(rdc_point, wgs84_base);
```

_The unit property Format is not recognised: a configuration that uses it stops with Unknown property 'Format'. Write SpatialReference instead._

## conversions within a coordinate system

### vector data to grid and vice versa

See [[Point 2 Grid]] and [[Grid 2 Point]] examples for how to convert [[vector data]] to [[grid data]] and vice versa.

### vector data expressed in different [[values units|values unit]]

conversions within a coordinate system, for instance to integer coordinates or from meter to hectometer can be configured in two steps:

1) configure the new [[values unit]] with an [[expression]] relating to the original values unit.
2) relate the coordinates with the [[value]] function

See the following example (point_yx takes the Y coordinate first, see [[XY order]]):
```
unit<float32> m               := BaseUnit('m', float32), Label = "meter";
unit<fpoint>  point_rd_base   : SpatialReference = "EPSG:28992";
unit<fpoint>  point_rd        := range(point_rd_base, point_yx(300000[m],0[m]), point_yx(625000[m],280000[m]));
unit<ipoint>  point_rd_ipoint := //values unit for rijksdriehoek coordinates in whole meters
  gridset(point_rd, point_yx(1f, 1f, point_rd), point_yx(0f, 0f, point_rd), ipoint);
unit<ipoint>  point_rd_hectom := //values unit for rijksdriehoek coordinates in hectometers
  gridset(point_rd, point_yx(100f, 100f, point_rd), point_yx(0f, 0f, point_rd), ipoint);

attribute<point_rd>        geometry        (DomainUnit, polygon);
attribute<point_rd_ipoint> geometry_ipoint (DomainUnit, polygon) := geometry[point_rd_ipoint];
attribute<point_rd_hectom> geometry_hectom (DomainUnit, polygon) := geometry[point_rd_hectom];
```

The point_rd_ipoint and point_rd_hectom values units are configured based on the base unit of this coordinate system: point_rd (in meters). Both are made with [[gridset]] from point_rd with offset 0: a cell size of 1 meter gives coordinates in whole meters, and a cell size of 100 meters gives coordinates in hectometers.

The geometry_ipoint [[attribute]] results in an integer variant of the geometry coordinates. The geometry_hectom attribute results in coordinates in hectometer.

## conversion issues

For [[polygon data|polygon]], converting coordinates might result in unexpected lines in the visualisation, see the next example:

![](images/ConvertCoordinatesIssue.png)

This is related to the polygon data model, using artificial lines between rings. This issue can be solved by [[cleaning the polygon geometry|clean polygon geometry]].

## see also

- [[coordinate system]]
- [[How to configure a coordinate system]]