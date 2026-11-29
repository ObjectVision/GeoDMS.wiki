*[[Geometric functions]] poly2allgrids*

## syntax

```
poly2allgrids(poly: polyDomain->*points, rasterDomain)
```

## definition

poly2allgrids(*poly*, *rasterDomain*) results in a cross-table with, for each polygon, all raster cell centres that lie inside it.

A raster cell centre can occur for several overlapping polygons, unlike in the result of [[poly2grid]], which relates each raster cell centre to one polygon at most. The result is a [[domain unit]] with two [[attributes|attribute]]:

```
unit<uint32> _ { 
   attribute<polyDomain> polygon_rel;
   attribute<rasterDomain> grid_rel;
}
```

The attribute `polygon_rel` is only created when polyDomain is non-void.

## conditions

- `poly` must have value composition `polygon`, aka `poly`, or `arc`, i.e. must contain sequences of points.
- The `rasterDomain` must be related to the same geographic projection as the values unit of `poly`.
- This function will fail if the number of cross-table entries is larger than 2^32-2. If you are uncertain that this will not be the case, use [[poly2allgrids_uint64]].

## see also

- [[poly2allgrids_uint64]]
- [[poly2grid]]
