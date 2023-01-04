The GeoDMS calculates with [memory arrays](https://en.wikipedia.org/wiki/Array_data_structure), to:

-   [[read data]] from and
-   [[write data]] to

(external) sources, [[StorageManagers|StorageManager]] are used.

## GDAL

Since version 6.045 The GeoDMS includes the [GDAL](https://en.wikipedia.org/wiki/GDAL) library as a [[StorageManager]] collection to read multiple
(spatial) data formats. To write data to and for some specific read functions, a set of GeoDMS specific StorageManagers can be used.

It is advised to configure source data items in one source data container, these data items can be referred to from any other location in the configuration.

Data can also be explicitly exported with the [[GeoDMS GUI]] to Ascii Grid, Bitmap/Tiff of Ascii Table or Shape File format with the File > Export Primary Data menu options.

## vector, grid and non spatial data

For spatial data a distinction is made in:

-   [[Vector data]]: [[point]], [[arc]] or [[polygon]] geometry data for [[one-dimensional domains|one dimensional domain]]
-   [[Grid data]]: [[attributes|attribute]] for [[two-dimensional domains|two dimensional domain]]

In GDAL this same distinction is used, [[gdal.vect]] is used for vector data, [[gdal.grid]] for grid data.

Non spatial data can be also partly be read with the gdal.vect StorageManager, but also by some other StorageManagers.