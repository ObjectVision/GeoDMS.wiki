## introduction

[Great-circle distances](wikipedia:Great-circle_distance "wikilink") between two points on a sphere given their [longitudes](wikipedia:Longitude "wikilink") and [latitudes](wikipedia:Latitude "wikilink") can be calculated with the [haversine formula.](wikipedia:Haversine_formula "wikilink")

The following example shows an implementation in the GeoDMS configuration. We thank [PBL](https://www.pbl.nl/) for making this example available.

## example haversine function

template DistanceMtrFromDegrees
{
  <I>// begin case parameters</I>
     attribute<float64> lat1_degrees (NL);
     attribute<float64> lat2_degrees (NL);
     attribute<float64> lon1_degrees (NL);
     attribute<float64> lon2_degrees (NL);
  <I>// end case parameters</span>

  attribute<float64> lat1_radian (NL) := lat1_degrees * pi() / 180.0;
  attribute<float64> lat2_radian (NL) := lat2_degrees * pi() / 180.0;
  attribute<float64> lon1_radian (NL) := lon1_degrees * pi() / 180.0;
  attribute<float64> lon2_radian (NL) := lon2_degrees * pi() / 180.0;           `

  attribute<float64>     deltaLon_radian (NL) := lon1_radian - lon2_radian;`
  attribute<float64>     deltaLat_radian (NL) := lat1_radian - lat2_radian;`
  attribute<float64>     a               (NL) := 
    sqr(sin(deltaLat_radian/2d)) + (((cos(lat1_radian) * cos(lat2_radian))) * sqr(sin(deltaLon_radian/2d)));
  attribute<units/meter> distance       (NL) := (2d * 6371000d * atan(sqrt(a) / (sqrt(1d - a))))[Units/Meter];
}