The StorageReadOnly [[property]] can be configured to **True**, indicating the storage is used to read data from, but not to write data to.

The default value for this property is: **False**.

## a calculated item that cannot be written

An item with a [[calculation rule|Expression]] and `StorageReadOnly = "True"` stops before it is calculated, with _Item has both a Calculation Rule and a read-only storage spec_. The same message stops a calculated item whose [[StorageType]] can only read, such as [[gdal.grid]] and [[gdal.vect]].

A calculated item whose [[StorageName]] names a file that exists and cannot be written also stops before it is calculated, also when StorageReadOnly is not set, and the message names that file:

```
The file that this item is written to exists and cannot be written:
'C:/LocalData/MyProject/result.str'
It has the read-only attribute.
```

On Windows such a file has the read-only attribute, which GeoDMS does not clear. On Linux it is a file whose permissions do not let the GeoDMS process write it, or one on a read-only file system. In both cases the file keeps its content. To have the item written, clear the read-only attribute or the permissions of the file, or give the item a StorageName that names another file.