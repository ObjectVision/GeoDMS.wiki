```
unit<spoint> WWL_relatie_database_dmgwet
: StorageName = "NETCDF:%RS_Lb_DataDir%/Gewassen/WWL_relatie_database.nc:dmgwet"
, StorageType = "gdal.grid"
, StorageReadOnly = "TRUE"
{
	attribute<float32> GridData : SqlString = "BANDS=1";
}

```