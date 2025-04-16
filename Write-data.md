Data is written to a storage with a [[StorageManager]] if:

-   At least the StorageName [[property]] is configured to a [[data item]] or it's [[parent item]]. Often, other StorageManager properties are also needed/useful.
-   The StorageManager supports writing data.
-   An [[expression]] is configured for the data item or derived from its parent item.
-   The property [[DisableStorage]] is not configured or set or set to false (default value).
-   The property [[StorageReadOnly]] is not configured or set to false (default value).
-   For GeoDMS versions since 17.x.x, the property [[StorageType]] = "" needs to be set explicitly to write. Recommended settings are StorageType = "gdalwrite.grid" and "gdalwrite.vect" for grids and vectors, respectively. For the native tif-driver set it to "tif".

The last two properties work hierarchically. If configured to a parent item, they also apply to each of their [[subitems|subitem]]. They can be overruled for specific subitems.

## example

Native tif-driver:
```
attribute<bool>   Make_per_AdminDomain      (AdminDomain) := IsDefined(poly2grid(WindBuffer, AdminDomain))
, StorageName = "%LocalDataProjDir%/BaseData/Grondgebruik/BGT/IsAutoWegBuffer.tif"
, StorageType = "tif";
```
Gdal tif-driver:
```
attribute<bool>   Make_per_AdminDomain      (AdminDomain) := IsDefined(poly2grid(WindBuffer, AdminDomain))
, StorageName = "%LocalDataProjDir%/BaseData/Grondgebruik/BGT/IsAutoWegBuffer.tif"
, StorageType = "gdalwrite.grid";
```

Gdal vector-driver:
```
unit<uint32> Municipalities := SomeOtherUnit
, StorageName = "%LocalDataProjDir%/BaseData/Municipalities.shp"
, StorageType = "gdalwrite.vect"
{
   attribute<rdc>   geometry (poly) := SomeOtherUnit/geometry;
}

Container RegionSets
, StorageName = "%LocalDataProjDir%/BaseData/RegionSets.gpkg"
, StorageType = "gdalwrite.vect"
{
   unit<uint32> Municipalities := SomeOtherUnit   
   {
      attribute<rdc>   geometry (poly) := SomeOtherUnit/geometry;
   }
}
```



```
container WithContext
{
   template export
   {
      // begin case parameters
      parameter<uint32> n;
      // end case parameters

      unit<uint32> i := range(uint32, 0, n)
      ,  StorageName = "= '%LocalDataProjDir%' + PropValue(., 'FullName') + '/i.dbf'"
      {
         attribute<uint32>  sqr  := id(i) * id(i);
         attribute<float64> sqrt := sqrt(float64(sqr));
      }
   }
   container exports
   {
      container a := export(30);
      container b := export(40);
   }
}
```

## file and folder

The StorageName property configures both the folder and the file name for the export. If the item for which the StorageName is configured is updated, the
resulting storage will be made. In the example, a file i.dbf is written when item i is updated. The folder consists of two components:

-   %LocalDataProjDir%, a [[placeholder|Folders and Placeholders]] referring to the LocalDataProjDir on your local machine
-   [[PropValue]] (., 'FullName'), a context string referring to the full path of the parent of the item with the StorageName. By using this context string, the resulting folder for the two case instantions will differ.

We would suggest always configuring both folder and file names. If no folder is configured, the storage will be written to your %ConfigDir%. If no file is configured, an error is generated.

Since GeoDMSVersion 7.140, you can also add the _%configname%_ placeholder to your folder name.
This is useful if your project consists of multiple configurations (e.g. Vesta).