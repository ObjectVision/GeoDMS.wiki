*[[Geometric functions]] poly2allgrids_uint64*

## syntax

```
poly2allgrids_uint64(poly: polyDomain->*points, rasterDomain)
```

## definition

poly2allgrids_uint64(*poly*, *rasterDomain*) works as [[poly2allgrids]], but its result has a uint64 [[domain unit]], so that the cross-table can have more than 2^32-2 entries. The result is a domain unit with two [[attributes|attribute]]:

```
unit<uint64> _ { 
   attribute<polyDomain> polygon_rel;
   attribute<rasterDomain> grid_rel;
}
```

The attribute `polygon_rel` is only created when polyDomain is non-void.

## see also

- [[poly2allgrids]]
