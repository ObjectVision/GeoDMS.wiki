---
title: Domain unit example
permalink: /Domain_unit_example/
---

[Configuration examples](/Configuration_examples "wikilink") Domain
unit/Table

## introduction

The one-dimensional (table) [domain unit](/domain_unit "wikilink")
corresponds to what in a database usually is called a table. The [domain
unit](/domain_unit "wikilink") unit defines the table and the **number**
([cardinality](/cardinality "wikilink")) and **order** of entries.
[Attributes](/attribute "wikilink") of this table have the configured
unit as [domain unit](/domain_unit "wikilink").

## configuration

[Domain units](/domain_unit "wikilink") can be configured in a
[GeoDMS](/GeoDMS "wikilink") configuration in three ways:

### explicitly configuring the [cardinality](/cardinality "wikilink") and order in the configuration

*example*

[`unit`](/unit "wikilink")<uint8>` direction: `[`nrofrows`](/NrofRows "wikilink")` = 4`
`{`
`   `[`attribute`](/attribute "wikilink")<string>` name  : ['North','East','South','West'];`
`   `[`attribute`](/attribute "wikilink")<string>` label := Name;`
`}`

In this example the [domain unit](/domain_unit "wikilink") direction is
configured with 4 entries (rows).

-   The [attribute](/attribute "wikilink") *name* is used to name each
    entry in the table (it is advised to use name for an
    [attribute](/attribute "wikilink"), of which the values can be used
    as [tree item](/tree_item "wikilink") names, see also [naming
    conventions](/naming_conventions "wikilink")) .
-   An [attribute](/attribute "wikilink") with as name: *label* is
    configured. This is advised, as these labels are presented every
    time the id of the domain or a [relation](/relation "wikilink")
    towards this domain is requested in a table. The label is presented
    after each [index numbers](/index_numbers "wikilink") between normal
    brackets. The labels are not copied to the clipboard or exported.

For [domain units](/domain_unit "wikilink") with a small number of
elements, this way of configuring is fine. If the number of entries/rows
and/or attributes increases, a configuration for a more user friendly
way of editing the data is presented in the: [tabular
data](/Configuration_file "wikilink") paragraph of the page:
[configuration files](/Configuration_file "wikilink") as [data
source](/Data_source "wikilink").

### deriving the [cardinality](/cardinality "wikilink") and order with an [expression](/expression "wikilink")

*Example*

[`unit`](/unit "wikilink")<uint32>` region := unique(GridDomain/regioncode);  `

In this example the [domain unit](/domain_unit "wikilink") region is
derived from the unique occurrences of the regioncode
[attribute](/attribute "wikilink") of a GridDomain [domain
unit](/domain_unit "wikilink").

We advice to use the [unique](/unique "wikilink") function mainly to
explore your dataset. If the set of entries of a domain is known,
configure this set explicitly (example 1). This make the configuration
less dependent on the occurrences of (all) values in your data and the
indexing persistent.

Except from the [unique](/unique "wikilink") function, [domain
units](/domain_unit "wikilink") are also often defined with the
[subset](/subset "wikilink"), [combine](/combine "wikilink") or
[union_unit](/union_unit "wikilink") functions.

### deriving the [cardinality](/cardinality "wikilink") and order from a [storage](/Data_source "wikilink")

*Example*

[`unit`](/unit "wikilink")<uint32>` region`
`: `[`StorageName`](/StorageName "wikilink")` = "%SourceDataProjDir%/region.shp"`
`, `[`StorageType`](/StorageType "wikilink")` = "gdal.vect";`

In this example the [cardinality](/cardinality "wikilink") and order of
the values in the domain unit are derived from the region
[Shapefile](/ESRI_Shapefile "wikilink").

If source data is read from a [storage](/Data_source "wikilink"), this
is the advised way of configuring the [domain](/domain_unit "wikilink").