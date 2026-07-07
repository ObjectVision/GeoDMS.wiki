For geometric operations on vector data, the GeoDMS uses functions from the [Boost Polygon](https://www.boost.org/doc/libs/1_67_0/libs/polygon/doc/index.htm) library (functions with the *bp_* prefix) and the [[boost geometry]] library.
The functions from the Boost Polygon library work in the GeoDMS on coordinates that need to be cast to integer coordinates.

More and more, functions from the [[boost geometry]] library are used as well, which also work on floating point coordinate data.

More recently, operators based on the [[geos|Geos]] library (functions with the *geos_* prefix) were added; these also work on floating point coordinate data and are recommended for most polygon operations.
