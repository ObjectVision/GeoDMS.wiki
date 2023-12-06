[[Configuration examples]] _Arc to grid_

This example is used to make a [[grid]] representation of an [[arc]], see the figure:

[[images/line2grid.png]]

In this figure the red arc is presented in the grid [[domain|domain unit]], the dark cells are the cells through which the arc passes.

## description

A [[dyna_point]] function is used to split up the lines in a set of points. Use as distance [[argument]] of the dyna_point function half the grid size of the grid domain(or less) if you want all cells passed through by the arc in the grid representation.   

An [[attribute]] of the arc domain, in this case roadtype, is made available for the segments and the dyna_point domain, in order to be used for the grid.

In the resulting grid three attribute are configured:
- _dyna_point_rel_: a [[relation]] for each grid cell towards the dyna_point domain.
- _is_road_: an boolean attribute indicating if the cell is passed through by an arc or not. Use this attribute if only this information is needed, as it is using the least memory.
- _roadtype_: an attribute of the original arc set made available for each cell. As a cell can contain multiple dyna_points, an aggregation method needs to be configured, in this example the [[modus]].        

## example
<pre>
container line2grid
{
   unit&lt;uint32&gt; arc: StorageName = "%SourceDataDir/OSM/roads.shp", StorageType = "gdal.vect"
   {
      attribute&lt;geometries/rdc&gt; geometry (arc) ;
      attribute&lt;uint8&gt;          roadtype; 
   }

   unit&lt;uint32&gt; segments := arc2segm(arc/geometry)
   {
      attribute&lt;uint8&gt; roadtype:= arc/roadtype[sequence_rel];
   }

   unit&lt;uint32&gt; dyna_point := dyna_point_with_ends(segments/point, segments/nextpoint, 50f)
   {
      attribute&lt;griddomain_100&gt; griddomain_100_rel := point[poly2grid/griddomain_100];
      attribute&lt;uint8&gt;          roadtype           := segments/roadtype[sequence_rel];
   }

   attribute&lt;dyna_point&gt; dyna_point_rel (griddomain_100) := invert(dyna_point/griddomain_100_rel);
   attribute&lt;bool&gt;       is_road                         := has_any(dyna_point/griddomain_100_rel);
   attribute&lt;uint8&gt;      roadtype       (griddomain_100) 
      := modus(dyna_point/wegtype, dyna_point/griddomain_100_rel);
}
</pre>