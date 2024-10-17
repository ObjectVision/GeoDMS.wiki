# Syntax

```
poly2allgrids(poly: polyDomain->*points, rasterDomain)
```

# Results in 

```
unit<uint32> _ { 
   attribute<polyDomain> polygon_rel;
   attribute<rasterDomain> grid_rel;
}
```
Note that the attribute `polygon_rel` is only created when polyDomain is non-void.

This function will fail if the number of raster-cells in polygons is larger than 2^32-2. If you are uncertain that this will not be the case, use [[poly2allgrids_uint64]]

# See also 
- [#295](https://github.com/ObjectVision/GeoDMS/issues/295)
- [[poly2allgrids_uint64]]
- [[poly2grid]]