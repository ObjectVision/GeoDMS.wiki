*[[Network functions]] Impedance interaction potential*

## interaction potential

In order to get tij and Mij, the calculated interaction potential and trip flow per od-pair, one can recalculate them from the results available from od:impedance,OrgZone_rel,DstZone_rel.

First define the impedance that the interaction uses as an extra sub-item of the resulting od-pair unit. When no alternative link impedance is given, that is the impedance itself:

```
attribute<float32> imp_ij := impedance;
```

When alternative(link_imp):alt_imp is used, the interaction uses the alternative impedance instead:

```
attribute<float32> imp_ij := alt_imp;
```

When a minimum impedance min_imp is given with OrgZone_min or DstZone_min, the interaction first raises the impedance to that minimum, so define imp_ij as

1.  max_elem(impedance, min_imp[OrgZone_rel]) when min_imp is given per origin zone,
2.  max_elem(impedance, min_imp[DstZone_rel]) when min_imp is given per destination zone, or just
3.  max_elem(impedance, min_imp) when it is a single value parameter, applied for all od-pairs,

with alt_imp in place of impedance when alternative(link_imp):alt_imp is used. The interaction potential is then

```
attribute<float32> t_ij := !IsDefined(imp_ij)
   ? 0f
   : distDecay == 0f
      ? 1f
      : imp_ij <= 0f
         ? 0f
         : imp_ij^-distDecay;
```

An od-pair without a route has an undefined impedance; such pairs only appear in the results when no filtering option (cut or limit) was used. A pair with an impedance of 0 or less gets a potential of 0 when distDecay is not 0, since imp_ij^-distDecay is not finite there. When filtering was used and every impedance is known to be above 0, the above can be simplified to

```
attribute<float32> t_ij := imp_ij^-distDecay;
```

The Mij can then be calculated with

```
attribute<float32> M_ij := D_i[OrgZone_rel] <= 0f
   ? 0f
   : t_ij * D_i[OrgZone_rel]^(demand_alpha - 1.0f);
```

if the demand for each zone i is assumed to be inelastic, i.e. demand_alpha == 0f, this can be simplified to

```
attribute<float32> M_ij := D_i[OrgZone_rel] <= 0f
  ? 0f
  : t_ij * (1f / D_i)[OrgZone_rel];
```

## see also

- [[Impedance general]]
- [[Impedance key entities]]
- [[Impedance functions]]
- [[Impedance options]]
- [[Impedance warning]]
- [[Impedance additional]]
- [[Impedance future]]
- [[Impedance links]]