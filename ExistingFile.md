*[[File, Folder and Read functions]] ExistingFile*

## syntax

- ExistingFile(*alternative*, *filename*)

## definition

ExistingFile(alternative, filename) results in a string value with the **full path name of the *filename*** [[argument]] if the file exists, and it returns the *alternative* argument if the file does not exist.

If no path information is configured, the default path for both arguments is the %ConfigDir% placeholder.

## applies to

- [[data items|data item]] or [literal](https://en.wikipedia.org/wiki/Literal_(computer_programming)) *alternative* and *filename* with string [[value type]]

## since version

6.026

## example

```
parameter<string> ExistingFile := ExistingFile('File does not exist', 'd:/tmp/test.txt');
```

*result: Updating this item results in the value 'd:/tmp/test.txt' if this file exists, and if not, the value 'File does not exist'.*


```
unit<uint32> blad
: StorageName     = "%AHN_Dir%/bladwijzer.gpkg"
, StorageType     = "gdal.vect"
, StorageReadOnly = "True"
, DialogData      = "rdc_meter_base"
{
	attribute<string> naam            := 'm_' + ahn;
	parameter<string> ExistingFileStr := 'ExistingFile(''File does not exist'', ''%AHN_Dir%/AHN4/DTM_tiled/@TN@.tif'')';
	attribute<string> ExistingFile    := ='union_data(.,'+asItemList(replace(ExistingFileStr, '@TN@', naam))+')';
	attribute<bool>   HasFile         := ExistingFile == 'c:/projdir/resample_05mtr_to_50mtr_ahn/File does not exist' ? false : true;
	
	unit<uint32> subset := select_with_attr_by_cond(., HasFile);
}
```
