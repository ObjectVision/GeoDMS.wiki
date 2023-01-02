---
title: ESRI Shapefile
permalink: /ESRI_Shapefile/
---

## file format

ESRI Shapefile contain [vector data](/vector_data "wikilink") and
related attribute data.

The ESRI Shapefile format always consists of (at least) three
accompanying files, with the extensions:

-   shp: containing the geographical information ([feature
    attribute](/feature_attribute "wikilink")).
-   shx. containing a spatial index.
-   dbf. containing tabular information describing the shapes. If a
    logical entity (like countries) consists of multiple shapes, the
    relation between the shapes and the logical entity is usually stored
    in this dbf file.

Often also a file with the extension prj is als available, container the
[projection](https://en.wikipedia.org/wiki/Map_projection) information.
This file is at the moment not (yet) used by the
[GeoDMS](/GeoDMS "wikilink") (projection information is configured
explicitly in the [GeoDMS](/GeoDMS "wikilink"))

The [GeoDMS](/GeoDMS "wikilink") supports at the moment
(multi)[point](/point "wikilink"), [arc](/arc "wikilink") and
[polygon](/polygon "wikilink") types ([Shape
types](https://en.wikipedia.org/wiki/Shapefile): 1,3, 5 and 8).

## StorageManagers

Shapefiles can be read with the gdal.vect
[StorageManager](/StorageManager "wikilink") and read and writen to with
the ShapeFile [StorageManager](/StorageManager "wikilink").

## Gdal.vect StorageManager

It is advised to use the gdal.vect
[StorageManager](/StorageManager "wikilink") for reading Shapefiles as
(in comparison to the ShapeFile StorageManager) as it is :

-   a litte faster
-   more generic
-   shorter to configure
-   supports segmented data.

### Examples (for [point](/point "wikilink"), [polygon](/polygon "wikilink") and [arc](/arc "wikilink") data)

[`unit`](/unit "wikilink")<uint32>` location`
`:   `[`StorageName`](/StorageName "wikilink")` = "%projDir%/vectordata/points.shp"`
`,   `[`StorageType`](/StorageType "wikilink")`  = "gdal.vect"`
`{`
`   `[`attribute`](/attribute "wikilink")<point_rd>` geometry;`
`   `[`attribute`](/attribute "wikilink")<string>`   name;`
`}`
` `
[`unit`](/unit "wikilink")<uint32>` region`
`:  `[`StorageName`](/StorageName "wikilink")` = "%projDir%/vectordata/region.shp"`
`,  `[`StorageType`](/StorageType "wikilink")`  = "gdal.vect"`
`{`
`   `[`attribute`](/attribute "wikilink")<point_rd>` geometry (polygon); `
`   `[`attribute`](/attribute "wikilink")<string>`   name;`
`}`

[`unit`](/unit "wikilink")<uint32>` road`
`:  `[`StorageName`](/StorageName "wikilink")` = "%projDir%/vectordata/road.shp"`
`,  `[`StorageType`](/StorageType "wikilink")`  = "gdal.vect"`
`{`
`   `[`attribute`](/attribute "wikilink")<point_rd>` geometry (arc);`
`   `[`attribute`](/attribute "wikilink")<string>`   name;`
`}`

The shp file is configured as [StorageName](/StorageName "wikilink") for
the [domain unit](/domain_unit "wikilink").

The dbf and shx files are not configured, but need to be available in
the same folder as the shp file. For the [domain
unit](/domain_unit "wikilink"), the DialogType
[property](/property "wikilink") is configured to *Map* and The
DialogData property to the [feature
attribute](/feature_attribute "wikilink") (*geometry*) to inform the
[GeoDMS GUI](/GeoDMS_GUI "wikilink") which features are used to
visualise [attributes](/attribute "wikilink") of this [domain
unit](/domain_unit "wikilink") in a map view.

The gdal.vect [StorageManager](/StorageManager "wikilink") supports
[segmented](/segment "wikilink") data. If the file has more than 50.000
records, the [StorageManager](/StorageManager "wikilink") results in a
[tiled domain](/Tiled_Domain "wikilink") with segments of maximum 50.000
entries.

If your dbf file already contains an attribute named geometry, use
another attribute name for the data from the .shp file, for instance
geom.

## Shapefile StorageManager

Shapefiles can also be read from or written to with the
[GeoDMS](/GeoDMS "wikilink") specific Shapefile
[StorageManager](/StorageManager "wikilink"). This
[StorageManager](/StorageManager "wikilink") is only advised for writing
data (reading is supported for backward compatibility).

### examples (for [point](/point "wikilink") and [polygon](/polygon "wikilink"))

[`unit`](/unit "wikilink")<uint32>` location:`[`StorageName`](/StorageName "wikilink")` = "%projDir%/data/location.dbf"`
`{`
`   `[`attribute`](/attribute "wikilink")<point_rd>` location : `[`StorageName`](/StorageName "wikilink")` = "%projDir%/data/location.shp";`
`   `[`attribute`](/attribute "wikilink")<string>`   name;`
`}`

[`unit`](/unit "wikilink")<uint32>` region: `[`StorageName`](/StorageName "wikilink")` = "%projDir%/data/region.dbf"`
`{`
`   `[`attribute`](/attribute "wikilink")<point_rd>` region (polygon) : `[`StorageName`](/StorageName "wikilink")` = "%projDir%/data/region.shp";`
`   `[`attribute`](/attribute "wikilink")<string>`   name;`
`}`

With this [StorageManager](/StorageManager "wikilink") the dbf file is
configured as [StorageName](/StorageName "wikilink") of the [domain
unit](/domain_unit "wikilink"). The number of elements is read from this
file. As with the gdal.vect
[StorageManager](/StorageManager "wikilink"), the DialogType property is
configured to *Map* and The DialogData property to the [feature
attribute](/feature_attribute "wikilink").

The [feature attribute](/feature_attribute "wikilink") with the
coordinates is configured as subitem of the [domain
unit](/domain_unit "wikilink"). This attribute is read from or written
to the explicitly configured .shp file. The shx file is not explicitly
configured, but the file needs to be available in the same folder as the
shp file.