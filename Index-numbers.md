GeoDMS operations work on [arrays](https://en.wikipedia.org/wiki/Array_data_structure) that contain the values of an attribute for each element of the domain of that attribute. Each domain element is identified by an ordinal, which identifies the position of the value for that element in each array for
that domain. This ordinal is a number, usually zero-based, or for a raster a point that identifies the row and the column; see [[XY-order]] for the order of the two.

By default the GeoDMS uses zero based numbers (both one- and two-dimensional) for index numbers. The start and end position can be overruled with the [[range]] function.

Index numbers are used in [[relations|relation]].

## id function

Index numbers can be calculated with the [[id]] function. The [[values unit]] of an index number is the [[domain unit]] for which the index numbers are calculated.