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
# Conditions
- `poly `must have value composition `polygon`, aka `poly`, or `arc`, i,e. must contain sequences of points.
- The `rasterDomain `must be related to the same geographic projection as the values unit of `poly`.
- This function will fail if the number of raster-cells in polygons is larger than 2^32-2. If you are uncertain that this will not be the case, use [[poly2allgrids_uint64]]

# Description

This function results in a cross-table having for each polygon all raster-centres that are inside that polygon, allowing for raster-centres to be found in multiple (overlapping) polygons, unlike the result of [[poly2grid]], which only represents one polygon per raster-centre.

Note that the attribute `polygon_rel` is only created when polyDomain is non-void.

# See also 
- [#295](https://github.com/ObjectVision/GeoDMS/issues/295)
- [[poly2allgrids_uint64]]
- [[poly2grid]]