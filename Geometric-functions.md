Geometric [[functions|Operators and functions]] calculate with the geometries (coordinates) of [[points|point]], [[arcs|arc]] and [[polygons|polygon]].

Many geometric operations exist in several implementations, and the prefix of the operator name says which. Four come from geometry libraries. `geos_` operators use [[GEOS|Geos]], the recommended default for most tasks: fast and numerically robust. `bg_` operators use boost geometry ([[boost geometry|boost-polygon]]) and are largely superseded by the `geos_` ones. `bp_` operators use [[boost polygon]], which only handles the integer coordinates of spoint and ipoint. `cgal_` operators use [[cgal]], which computes exactly and is much slower.

The fifth family, `dms_`, is implemented by GeoDMS itself. It works on input that is not valid, with rings that cross, touch or overlap themselves or each other or do not close, which it reads under the even-odd rule, and it takes an optional grid size as the tolerance at which near-coincident vertices and slivers merge. See [[dms polygon operators]] for that family and [[Cleaning invalid polygons]] for a worked example.

[[polygon operators]] shows per operation which of these implementations exist, and compares the libraries. The sub-pages list the operators by the geometry they take:

- [[point operators]]
- [[polygon operators]]
- [[dms polygon operators]]
- [[point-arc operators]]
- [[point-polygon operators]]
- [[arc-polygon operators]]
- [[coordinate conversion operators]]
