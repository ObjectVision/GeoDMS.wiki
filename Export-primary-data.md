_[[User Guide GeoDMS GUI]]_ - export primary data

## activate export
Source data and model results can be exported to different formats. Select a [[data item]] in the [[TreeView]] and activate the menu option: _Export Primary Data_ on a data item or a [[container]] with direct data items.  

After activating the following dialog appears (in this case for a container with neighborhood data).

![](images/GUI/exportprimarydata.png)<br>

## Vector/Raster

The dialog has two tabs, Vector or Raster. Based on the [[domain unit]] of the data items to be exported, a tab is presented:
- Vector for [[one dimensional domains|One dimensional domain]]
- Raster for [[two dimensional domains|Two dimensional domain]] 

both tabs work in a similar way.

The following options can be set:
- **Foldername**: data is exported to one or multiple files, in the foldername set here. With the button a foldername can be selected or can be typed in the text box. By default the folder name is the name of your LocalDataDir [[placeholder|Folders and Placeholders]] and the path of the item exported.
- **Filename (no extension)**: as for some formats (e.g. [[ESRI Shapefile]]), multiple actual files are written in an export, in this textbox the part of the filename can be set without the file extension. The actual files that will be written are presented in the _Resulting filename(s)_ box in the dialog.     
- **Format**: From a combobox a selection can be made for the format, based on the characteristics of the data. New formats can be added in the future. **Since GeoDMS 20.29.0** the vector formats start with CSV, [[GeoParquet|Parquet]], [[GeoPackage|Geopackage]] and [[ESRI Shapefile]], in that order, and for an item with geometry the dialog proposes GeoParquet (see _the proposed format_ below). A table without geometry still gets CSV.
- **Use native driver**: for some formats, a native GeoDMS [[StorageManager]] and a [[GDAL]] driver is available to export data. With this checkbox you can indicate if you want to use the native (checked) or GDAL (unchecked) driver. In some cases only one option is available and the setting can not be changed. **Since GeoDMS 20.18.0** the checkbox starts ticked for every format that has a native driver, and once you tick or untick it for a format it stays that way for the rest of the GUI session. Before, it was ticked only the first time the dialog was opened after starting the GUI and unticked on every later opening, so the same export could take a different route depending on how many times you had opened the dialog.

With the Export button the actual data is exported. 

## the proposed format

**Since GeoDMS 20.29.0** the dialog proposes [[GeoParquet|Parquet]] (`.parquet`, written with
[[gdalwrite.vect]]) for an item with geometry. Before, it proposed the [[ESRI Shapefile]] with
the native writer. A shapefile has limits that the newer formats do not: attribute names are
cut to 10 characters in the `.dbf`, a string field holds at most 254 characters, the `.shp`
and the `.dbf` are limited to 2 GB each, and one export is four files that get separated when
they are passed on. A GeoParquet is one file, usually much smaller than the same data as a
GeoPackage or a shapefile, and writing the same data twice gives the same bytes.

Not every receiver reads GeoParquet. QGIS 3.40 reads and writes it, and Esri documents
GeoParquet support in ArcGIS Pro, but the CRAN build of the R package `sf` for Windows (1.1.3)
has no Parquet driver, so `st_read` cannot open the file. For such a receiver choose
[[GeoPackage|Geopackage]], the next format in the list. The shapefile is still there, below it.

What changes on upgrading:

- An export with the proposed settings now writes a `.parquet` where it wrote a `.shp`, `.shx`,
  `.dbf` and `.prj`. A process that picks up the shapefile has to read the GeoParquet, or the
  modeller has to choose ESRI Shapefile in the dialog. The same goes for the
  [[ExportPrimaryData|Gui-scripting]] verb of a GUI test script, which takes the proposed
  settings.
- Polygons whose rings run counterclockwise get a negative [[area]]. After a round trip through
  a GeoParquet or a GeoPackage their area comes back with the opposite sign, positive; through
  the native shapefile writer and reader it comes back unchanged. Polygons whose rings run
  clockwise come back with the same area from all three.

## a container of several tables

When the item is a [[container]] whose sub-items are tables of different [[domain units|domain unit]],
each table is exported.

**Since GeoDMS 20.29.0** such a container counts as an item with geometry when one of its tables
has geometry, so the dialog proposes GeoParquet for it and offers the formats that require
geometry. Before, the dialog only looked at the container and its direct sub-items, the tables
themselves, and not at the geometry inside them: it proposed CSV, and GeoPackage, ESRI Shapefile,
GML and GeoJSON were disabled.

**Since GeoDMS 20.29.0** a format that holds one table per file,
CSV, GeoParquet, GeoJSON, ESRI Shapefile and DBF, writes a file per table, in a folder named
after the export: `<Foldername>/<Filename>/<table name>.<extension>`. The _Resulting filename(s)_
box lists those files. GeoPackage, GML and XML still write one file with a layer per table, and
the layers are now named after the tables.

Before 20.29.0 only the native CSV and shapefile writers wrote a file per table, the shapefile
into a folder called `<Filename>.shp`. The other formats put all tables in the one file. Where
they could be chosen, GeoJSON and the GDAL shapefile writer (_Use native driver_ unticked) failed
at the second table, GDAL's CSV writer wrote the columns of all tables into a single file, and the
native DBF writer refused the container with _Storage expected an unabiguous domain_. The layers
of a GeoPackage were called `DbTable`, `DbTable1`, and so on.

## what is exported

An export writes the [[feature attribute]] of the selected table plus all its other
[[attributes|attribute]] of the same [[domain unit]] — for an [[ESRI Shapefile]] that is the
`.shp` and the `.dbf`, for a [[geopackage]] the geometry and the attribute columns of the layer.

**Since GeoDMS 20.18.0** that also holds when the item you select *is* the feature attribute.
Before, selecting the feature attribute exported the geometry alone: a shapefile without its
`.dbf`, or a GeoPackage layer without any attribute column. QGIS opens such a file, ArcGIS Pro
refuses it. It was easy to run into without noticing, because the *Resulting filename(s)* box
lists the `.dbf` either way.

You were most likely to hit this when the domain unit had no map relation — no
`DialogType = "map"` with a `DialogData` naming the feature attribute, and no sub-item named
literally `geometry`. Without one, the other attributes of the table open as a table and the
feature attribute is the only item that opens as a map, so it is the obvious thing to select
before exporting. The map relation is worth configuring for other reasons (see [[DialogData]]),
but it is no longer needed to get a complete export.

A second defect had the same effect and is fixed in the same version: an ESRI Shapefile export
with **Use native driver** ticked wrote no `.dbf` at all, for any selected item, in every GeoDMS
release since 2023. The attributes reported *Failure during Writing* in the [[eventlog]] while
the dialog still reported success.

## a failed export now says so

**Since GeoDMS 20.18.0** the dialog reports an export that failed, in an error box naming the
reason, and stays open so you can correct a setting and retry. Before, it ended in
*"Export ready, close dialog"* whether or not anything had been written.

Note what this means when upgrading: an export that has always appeared to succeed can start
reporting an error on the first run after the upgrade. Nothing became more fragile — the failure
was there before and was being swallowed. The [[eventlog]] shows which item failed and why.

 
