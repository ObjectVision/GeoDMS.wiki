A domain unit defines the [entity](https://en.wiktionary.org/wiki/entity) to which an [[attribute]] belongs.

Domain unit can be:

- [[Geographic|Geography]], e.g. a set of countries, Nuts2 regions, or a range of raster cells.
- Model objects, e.g. a set of houses, services, or streets. 
- [[Class domain unit|Classification]] like Corine, EHS, Percentage_10K, often configured as domain unit of a Classification Scheme.

As data is often read from an external [[storage|Data Source]] (database or file) as tables, domains can be defined as being the range of rows of such external table.

The GeoDMS supports both [[one-dimensional (table)|one dimensional domain]] and [[two-dimensional (raster)|Two dimensional domain]] domains. The [[value type]] of the domain unit defines the number of dimensions and the [[cardinality]]. The allowed unit types can be found in the CanBeDomain column of the value type table.

## tiled/segmented Data

A domain unit also defined a tiling or segmentation of the related attribute data. Default segmentation for integral domains is 2^16 rows per segment; default tiling of raster domain sis 256 x 256 rows and columns per tile. Domain units can be defined with different tile of segment sizes and even with irregular tilings that don't fully cover a rectangular bounding box, which can be convenient for highly non rectangular study areas.
Only domains with unit types of more that 2 bytes (all point types, uint32, int32, uint64 or int64) can define a tiling or segmentation.

## configuration

See [[domain unit example]] for how to configure domain units.