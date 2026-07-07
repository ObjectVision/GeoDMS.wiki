For geometric operations on vector data, the GeoDMS uses functions from two Boost libraries:

- [Boost Polygon](https://www.boost.org/doc/libs/1_67_0/libs/polygon/doc/index.htm) (functions with the *bp_* prefix), which works on coordinates that need to be cast to integer coordinates.
- [Boost Geometry](https://www.boost.org/doc/libs/1_80_0/libs/geometry/doc/html/index.html) (functions with the *bg_* prefix), which also supports floating point coordinates.

For most polygon operations, the operators based on the [[geos|Geos]] library (functions with the *geos_* prefix) are now advised; these also work on floating point coordinates.
