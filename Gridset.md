*[[Unit functions]] gridset*

## syntax

- gridset(*coordinate_unit*, *size*, *offset*, *valuetype*)

## definition

gridset(*coordinate_unit*, *size*, *offset*, *valuetype*) configures a [[grid domain]] with a [[projection]] to a [wikipedia:Geographic_coordinate_system|coordinate system (e.g. Lat long or RD [EPSG:28992])]].

The gridset function has the following arguments:

- the *baseunit* in which the [[coordinates of the coordinatesystem|how to configure a coordinate system]] are expressed;
- the *size* of the grid cells in both X and Y directions, expressed in the [[base unit]];
- the *offset*, the coordinates of the top left coordinate, expressed in the base unit;
- the *[[value type]]* of the resulting [[domain unit]] (in earlier versions the value type was configured as string, this is not supported anymore).

## applies to

- [[unit]] *baseunit* with a Point value type
- [[parameter]] or literal *size* is with a Point value type
- parameter or literal *offset* is with a Point value type
- *valuetype* with a Point value type of the group CanBeDomainUnit

## conditions

The [[values unit]] of the *baseunit*, *size* and *offset* [[arguments|argument]] must match.

## example
<pre>
unit&lt;fpoint&gt; rdc_m := range(fpoint, point(300000f,0f), point(625000f,280000f))
,  label = "rijksdriehoekmeting in meters";

unit&lt;spoint&gt; rdc_100 := range(
      <B>gridset(</B>
          rdc_m
         ,point(  -100f,   100f, rdc_m)
         ,point(625000f, 10000f, rdc_m)
         ,spoint
      <B>)</B>
      ,point(   0s,    0s)
      ,point(3250s, 2700s)
   );
</pre>