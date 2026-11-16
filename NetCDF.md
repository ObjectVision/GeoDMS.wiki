GeoDMS reads a variable of a NetCDF file as a grid with [[gdal.grid]] and a StorageName `NETCDF:<file>:<variable>`, as in this example.

```
unit<spoint> WWL_relatie_database_dmgwet
: StorageName = "NETCDF:%RS_Lb_DataDir%/Gewassen/WWL_relatie_database.nc:dmgwet"
, StorageType = "gdal.grid"
, StorageReadOnly = "TRUE"
{
	attribute<float32> GridData : SqlString = "BANDS=1";
}

```