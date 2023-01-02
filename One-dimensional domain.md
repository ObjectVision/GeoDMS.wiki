---
title: One-dimensional domain
permalink: /One-dimensional_domain/
---

## table

The one-dimensional [domain unit](/domain_unit "wikilink") corresponds
to what in a database usually is called a table. in the
[GeoDMS](/GeoDMS "wikilink") this [domain unit](/domain_unit "wikilink")
defines the number of but also the order of elements.
[Attributes](/attribute "wikilink") in the table have the configured
unit as [domain unit](/domain_unit "wikilink").

Usually uint8 or uint32 [value types](/value_type "wikilink") are used
for one-dimensional [domain units](/domain_unit "wikilink").

The uint8 [value type](/value_type "wikilink") is used for domains with
a limited set of elements, e.g. for class units. The maximum number of
elements of a uint8 domain is 254.

For [domain units](/domain_unit "wikilink") with more elements, up to
4.294.967.294 elements, use a uint32 [value
type](/value_type "wikilink"). Other less frequentlty used [value
type](/value_type "wikilink") as [domain units](/domain_unit "wikilink")
are:

-   bool/uint2/uint4 types for domains with a very limited set of
    elements
-   uint64 in a 64 bits environment for domain with more than
    4.294.967.294 elements.

See the column MaxValue in the [value type](/value_type "wikilink")
table for their maximum number of elements. Note: there might be some
issues with using bool/uint2/uint4 [value type](/value_type "wikilink")
as domain, in that case the uint8 [value type](/value_type "wikilink")
is advised.

It is advised to use [value types](/value_type "wikilink") with smaller
sizes if possible and only bigger sizes if necessary, this limits the
amount of memory used and increases the model performance.

## views

A set of [relational functions](/relational_functions "wikilink") is
available to configure new [domain units](/domain_unit "wikilink"),
based on the content of other items.

In [relational
database](https://en.wikipedia.org/wiki/Relational_database) terms this
relates to the concept of a view, but is not the same. In a [relational
database](https://en.wikipedia.org/wiki/Relational_database), a view
usually results in a collection of attributes, the definition of the
view (number of elements and order) is implicitly derived from the query
string resulting in the view.

In the [GeoDMS](/GeoDMS "wikilink") the resulting [domain
unit](/domain_unit "wikilink") needs to be configured explicitly with a
[relational function](/Relational_functions "wikilink") (for example
with [subset](/subset "wikilink") for a selection of data elements of an
origin domain).

Examples

[`unit`](/unit "wikilink")<uint32>` building`
`:   StorageName = "%SourceDataDir%/BAG/pand.shp"`
`,   StorageType = "gdal.vect"`
`{`
`   `[`attribute`](/attribute "wikilink")<fpoint>` geometry;`
`   `[`attribute`](/attribute "wikilink")<uint32>` buildingyear;`
`}`

`unit`<uint8>` ehs_class: NrOfRows = 8`
`{`
`   `[`attribute`](/attribute "wikilink")<uint32>` color:`
`   [`
`       rgb(255,  0,  0)`
`      ,rgb(255,128,  0)`
`      ,rgb(255,255,  0)`
`      ,rgb(128,128,128)`
`      ,rgb(  0,255,255)`
`      ,rgb(  0,  0,255)`
`      ,rgb(  0,255,  0)`
`      ,rgb(  0,  0,  0)`
`   ];`
`}`

In the first example (building) the data is read from a
[Shapefile](https://nl.wikipedia.org/wiki/Shapefile), the number of
elements of the [domain unit](/domain_unit "wikilink")
([cardinality](/cardinality "wikilink")) is derived from the number of
records in the [Shapefile](https://nl.wikipedia.org/wiki/Shapefile).

In the second example (ehs_class) the NrOfRows property is configured to
define the [cardinality](/cardinality "wikilink").

In both example [subitems](/subitem "wikilink") are configured
(geometry, buildingyear and color). As these data item have their
[domain units](/domain_unit "wikilink") as parent item, the [domain
unit](/domain_unit "wikilink") is derived from the [parent
item](/parent_item "wikilink") and has to be configured explicitly.