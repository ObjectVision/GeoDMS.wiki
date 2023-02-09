*[[Configuration examples]] CBS gemeente/wijk/buurt kaart*

In many applications the CBS gemeente/wijk/buurt maps are used to visualise data at the municipality, quarter or neighborhood level or to use data available at these levels.

The data can de downloaded from the CBS website, e.g. for the year 2022 from the downloads paragraph of: 
https://www.cbs.nl/nl-nl/dossier/nederland-regionaal/geografische-data/wijk-en-buurtkaart-2022

After downloading, unzip the files to a folder, e.g. %SourceDataDir%/CBS/2022. The data is available in [[ESRI Shapefile]] and in [[Geopackage]] format.

## Example 1, Shapefiles

<pre>
container SourceData
{
   unit&lt;float32&gt; m            := baseunit('meter', float32);
   unit&lt;fpoint&gt; point_rd_base : Format     = "EPSG:28992";
   unit&lt;fpoint&gt; point_rd      := range(point_rd_base, point(300000[m],0[m]), point(625000[m],280000[m]));

   container CBS_2022 // https://www.cbs.nl/nl-nl/dossier/nederland-regionaal/geografische-data/wijk-en-buurtkaart-2022
   {
      unit&lt;uint32&gt; gemeente: StorageName = "%SourceDataDir%/CBS/2022/gemeente_2022_v1.shp"
      ,  StorageType     = "gdal.vect"
      ,	 StorageReadOnly = "True"
      {
         attribute&lt;point_rd&gt; geometry (polygon);
      }

      unit&lt;uint32&gt; wijk: StorageName = "%SourceDataDir%/CBS/2022/wijk_2022_v1.shp"
      ,  StorageType     = "gdal.vect"
      ,  StorageReadOnly = "True"
      {
         attribute&lt;point_rd&gt; geometry (polygon);
      }

      unit&lt;uint32&gt; buurt: StorageName = "%SourceDataDir%/CBS/2022/buurt_2022_v1.shp"
      ,  StorageType     = "gdal.vect"
      ,  StorageReadOnly = "True"
      {
         attribute&lt;point_rd&gt; geometry (polygon);
      }
   }
}