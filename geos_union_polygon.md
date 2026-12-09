*[Geometric functions](Geometric-functions) > geos_union_polygon*

## syntax

* geos_union_polygon(*polygon_data_item*)
* geos_union_polygon(*polygon_data_item*, *partition_attribute*)

## description

geos_union_polygon(*polygon_data_item*) dissolves all polygons in the *polygon_data_item* into a single polygon by computing the union of all elements. The result has a void domain (one geometry per configuration).

geos_union_polygon(*polygon_data_item*, *partition_attribute*) dissolves polygons grouped by the *partition_attribute*. Polygons sharing the same partition value are merged together. The result has a domain derived from the values unit of the *partition_attribute*.

This is equivalent to a "dissolve by attribute" operation in GIS terminology.

The *geos_* prefix of the function name indicates that the implementation of the operator uses GEOS.

A polygon that is not valid is repaired, with its outer rings as shells and its holes subtracted, also when it is the only polygon of its result; see [invalid polygons](Geos#invalid-polygons).

Only [dpoint](Dpoint) (double precision) coordinates are supported for GEOS-based polygon operations. For [fpoint](Fpoint) coordinates the operator fails with *Cannot find operator for these arguments*. Convert the geometry to dpoint first, for example `geos_union_polygon(geometry[rdc_dpoint])` with a dpoint unit `rdc_dpoint` in the same coordinate system.

## applies to

* [attribute](Attribute) *polygon_data_item* with a polygon [value type](Value-type)
* [attribute](Attribute) *partition_attribute* (optional) with a [categorical](Categorical) value type, domain matching *polygon_data_item*

## conditions

1. The [composition type](Composition) of the *polygon_data_item* needs to be polygon.
2. The order of points in the *polygon_data_item* needs to be clockwise for exterior bounds and counterclockwise for holes (right-hand-rule).
3. When a *partition_attribute* is provided, its domain must match the domain of *polygon_data_item*.

## since version

14.0

## example

```
// Dissolve all districts into one polygon
parameter<dpoint> country_geometry := geos_union_polygon(district/geometry);

// Dissolve districts grouped by province
attribute<dpoint> province_geometry (province) := geos_union_polygon(district/geometry, district/province_rel);


unit<uint32> SinglePolygon := range(uint32, 0, 1)
{
	attribute<rdc_meter> geometry (poly) := geos_union_polygon(province/geometry, const(0[.], province));
}

unit<uint32> Union_with_parameter_poly := union_unit(province, void)
{
	attribute<rdc_meter> geometry  (poly) := union_data(., province/geometry, geos_union_polygon(province/geometry));
}
```

## see also

* [geos_polygon](geos_polygon)
* [geos_split_union_polygon](geos_split_union_polygon)
* [bp_union_polygon](bp_union_polygon)
* [[Dissolve (merge geometries)|Dissolve-(merge-geometries)]]


