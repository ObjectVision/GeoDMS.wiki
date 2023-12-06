[[Configuration examples]] _Arc to grid_

This example is used to make a [[grid]] representation of an [[arc]], see the figure:

[[images/line2grid.png]]

In this figure the red arc is presented in the grid domain, the dark cells are the cells through which the arc passes.

## description

A [[dyna_point]] function is used to split up the lines in a set of points. Use as distance [[argument]] of the dyna_point function half the grid size of the grid domain(or less) if you want all cells passed through by the arc in the grid representation.     

## example
<pre>
container line2grid
{
   unit&lt;uint32&gt; arc: StorageName = "%SourceDataDir/OSM/roads.shp", StorageType = "gdal.vect"
   {
      attribute&lt;geometries/rdc> geometry (arc) ;
      attribute&lt;uint8&gt;       wegtype        ; 
   }

   unit&lt;uint32&gt; segments   := arc2segm(arc/geometry)
   {
      attribute&lt;uint8&gt; wegtype := arc/wegtype[sequence_rel];
   }

   unit&lt;uint32&gt; dyna_point := dyna_point_with_ends(segments/point, segments/nextpoint, 50f)
   {
      attribute&lt;poly2grid/griddomain_100&gt; griddomain_100_rel := point[poly2grid/griddomain_100];
      attribute&lt;uint8&gt;                    wegtype            := segments/wegtype[sequence_rel];
   }

   attribute&lt;dyna_point&gt; dyna_point_rel (griddomain_100) := invert(dyna_point/griddomain_100_rel);
   attribute&lt;uint8&gt;      wegtype        (griddomain_100) 
      := modus(dyna_point/wegtype, dyna_point/griddomain_100_rel);
}
</pre>