## default

By default the order and interpretation of the two point coordinates in the GeoDMS [[Geometric functions]] is Y and then X (row column). This originates from the fact that the GeoDMS was developed to calculate mainly with [[grid data]], in which the row is usually the [major order](https://en.wikipedia.org/wiki/Row-_and_column-major_order) and left index and column the minor order and right index.

## setting

Later on, when the GeoDMS was used more and more for projects using also (and mainly) [[vector data]], a setting was introduced in the [[config.ini]] to set the coordinate order to (X,Y) to overrule the default (Y, X) order.

**YX** : For projects with mainly [[grid data]] we did advice to keep the default orientation Y, X. No settings has to be added to the config.ini or the following setting can be added:

<pre>
ConfigPointColRow=0
</pre>

**XY** : For projects with mainly [[vector data]] we did advice to overrule the order to X, Y by the following setting in the config.ini file:

<pre>
ConfigPointColRow=1
</pre>

Starting from GeoDsm 14.9.0, the usage of the point function and point literal syntax is marked as depreciated as part of a step-by-step plan to phase out the usage of the (sometimes unexpected) configuration of the coordinate order with this setting. 
* Starting from GeoDMS 14.9.0,  advice to use the point_xy(first, second, optional coordinate unit) to specifically provide coordinates in tradisional gis order. The usage of functions that depend on the ConfigPointColRow setting now result in a depreciation warning. For the PROJ functions, all coordinates are converted from dms-order to projection specific order and after conversion back, depending on the destination SRS.
* We've planned to internally revert the (first=row, second=col) order to (first=x, second=y) order to guarantee that dms-order == traditional-gis-order in GeoDms 15.0.0; we expect the Area function and boost::polygon clipping functions to be unaffected (as its implementation takes the definition of the dms-order into account), but conversions to string, csv output, and table-column representation will be affected.
* in a later version, the old functions that depend on the ConfigPointColRow setting will become obsolete.


## examples

The following two examples show how to configure a geographic [[Grid Domain]], based on the setting for the X,Y order:

**I** (default order of **Y, X**):

<pre>
unit&lt;fpoint&gt; rdc_meter: Range = "[{300000, 0}, {625000, 280000})";

parameter&lt;rdc_meter&gt; TopLeftCoord := point(float32(625000), float32(10000), rdc_meter);

parameter&lt;int16&gt; nrofrows := int16(3250);
parameter&lt;int16&gt; nrofcols := int16(2700);

unit&lt;spoint&gt; rdc_100m
:=  range(
      gridset(
         rdc_meter
        ,point(float32(-100), float32(100), rdc_meter)
        ,TopLeftCoord
        ,spoint
      )
      ,point(int16(0), int16(0))
      ,point(nrofrows, nrofcols)
   )
,  Descr = "rdCoords/100m van NW naar SE (3250 rows, 2700 cols)";
</pre>

**II** (order overruled to **X, Y**):

<pre>
unit&lt;fpoint&gt; rdc_meter: Range = "[{0, 300000}, {280000, 625000})";

parameter&lt;rdc_meter&gt; TopLeftCoord := point(float32(10000), float32(625000), rdc_meter);

parameter&lt;int16&gt; nrofrows := int16(3250);
parameter&lt;int16&gt; nrofcols := int16(2700);

unit&lt;spoint&gt; rdc_100m
 :=  range(
       gridset(
          rdc_meter
         ,point(float32(100), float32(-100), rdc_meter)
         ,TopLeftCoord
         ,spoint
       )
       ,point(int16(0), int16(0))
       ,point(nrofcols, nrofrows)
   )
,  Descr = "rdCoords/100m van NW naar SE (3250 rows, 2700 cols)";
</pre>

**III** (advised from GeoDMS 14.9.0):

<pre>
unit&lt;fpoint&gt; rdc_meter := Range(fpoint, point_xy(0, 300000), point_xy(280000, 625000));

parameter&lt;rdc_meter&gt; TopLeftCoord := point_xy(float32(10000), float32(625000), rdc_meter);

parameter&lt;int16&gt; nrofrows := int16(3250);
parameter&lt;int16&gt; nrofcols := int16(2700);

unit&lt;spoint&gt; rdc_100m
 :=  range(
       gridset(
          rdc_meter
         ,point_xy(float32(100), float32(-100), rdc_meter)
         ,TopLeftCoord
         ,spoint
       )
       ,point_xy(int16(0), int16(0))
       ,point_xy(nrofcols, nrofrows)
   )
,  Descr = "rdCoords/100m van NW naar SE (3250 rows, 2700 cols)";
</pre>

