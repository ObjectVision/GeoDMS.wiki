*[[Geometric functions]] split_multi_linestring*

## syntax

- split_multi_linestring(*arc_poly_dataitem*) 

## definition

split_multi_linestring (*arc_poly_dataitem*) <B>results in a new uint32 [domain-unit](https://geodms.nl/docs/domain-unit.html) with polygons, split up by a null value as separator in the arc_poly_dataitem [argument](https://geodms.nl/docs/argument.html).</B>

The split_polygon functions generates two subitems:

- geometry: the [[geometry]] of the new polygons. This [[attribute]] has the same [[values unit]] as the *arc_poly_dataitem* argument.
- org_rel: a [[relation]] for the new domain towards the domain of the *arc_poly_dataitem* argument.


## example

```
unit<uint32> splitted_multi_linestring := split_multi_linestring (arc_poly_dataitem);
```

The number of entries of this unit is the number of null coordinates in the arc_poly_dataitem plus 1.
