*[[Configuration examples]] Arc to grid*

This example is used to make a grid representation of an arc, see the figure

[[images/line2grid.png]]

## example
<pre>
unit&lt;uint16&gt; earthquake
:  StorageName      = "%SourceDataDir%/physics/earthquakes.shp"
,  StorageType      = "gdal.vect"
,  StorageReadOnly  = "True"
{
   attribute&lt;LatLong&gt; geometry (polygon); <I>// LatLong must be the coordinate system unit</I>
   attribute&lt;int32&gt;   zone;               <I>
   // HeatOption must be an attribute in the dbf file accompanying the shp file </I>
}

attribute&lt;earthquake&gt; earthquake_rel (gtopo) := poly2grid(earthquake/geometry, gtopo); <I>
  // gtopo must be the grid domain unit referring to the LatLong coordinate system unit </I>
attribute&lt;int32&gt;      zone           (gtopo) := earthquake/zone[earthquake_rel];
</pre>