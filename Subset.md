---
title: Subset
permalink: /Subset/
---

*[Relational functions](/Relational_functions "wikilink") subset*

## syntax

-   subset(*condition*)

## definition

subset(*condition*) results in a new [domain
unit](/domain_unit "wikilink") with a [relation](/relation "wikilink")
to the entries of the [domain unit](/domain_unit "wikilink") of the
condition, for which the values of the *condition*
[argument](/argument "wikilink") are true.

The resulting [value type](/value_type "wikilink") of the [domain
unit](/domain_unit "wikilink") is derived from the [domain
unit](/domain_unit "wikilink") of the *condition*
[argument](/argument "wikilink"):

-   uint32 for conditions with uint32, boolean, spoint or wpoint [value
    type](/value_type "wikilink")
-   uint8 for conditions with uint8 [value type](/value_type "wikilink")
-   uint16 for conditions with uint16 [value
    type](/value_type "wikilink")
-   uint64 for conditions with uint64, ipoint or upoint [value
    type](/value_type "wikilink")

The explicit *subset_uint32*, *subset_uint16* and *subset_uint8*
functions can be used in the same manner as the subset function, to
create a new [domain unit](/domain_unit "wikilink") with an explicit
[value type](/value_type "wikilink").

## description

The subset function generates a [subitem](/subitem "wikilink"), named
*Nr_OrgEntity*. This [data item](/data_item "wikilink") contains the
[relation](/relation "wikilink") towards the [domain
unit](/domain_unit "wikilink") of the *condition*
[argument](/argument "wikilink").

The *Nr_OrgEntity* [data item](/data_item "wikilink") can be used in a
[lookup](/lookup "wikilink") function to relate
[attributes](/attribute "wikilink") to the new
[domain](/domain_unit "wikilink"), see the example.

## applies to

-   *condition* must be a boolean [attribute](/attribute "wikilink") or
    [subexpression](/Subexpressions "wikilink") resulting in boolean
    values.

## since version

5.15

## selecting all attributes of a table

The Subset function results in a new [domain
unit](/domain_unit "wikilink"). [Attributes](/Attribute "wikilink") for
this new domain need to be configured explicitly, see the example.

It is possible to configure all [attributes](/attribute "wikilink")
(e.g. read from a .csv file) for the Subset [domain
unit](/domain_unit "wikilink") with a script example presented below in
the example, selecting all attributes paragraph.

## example

[`unit`](/unit "wikilink")<uint32>` ZHCities := `**`subset`**`(City/RegionCode == 200)`
`{`
`    `[`attribute`](/attribute "wikilink")` `<string>` name := City/Name[Nr_OrgEntity];`
`}`

|                 |           |
|-----------------|-----------|
| City/RegionCode | City/Name |
| 100             | Amsterdam |
| 200             | Rotterdam |
| 300             | Utrecht   |
| 200             | Den Haag  |
| 400             | Eindhoven |
| null            | Haarlem   |
| 400             | Tilburg   |

*domain City, nr of rows = 7*

|                       |               |
|-----------------------|---------------|
| ZHCities/nr_OrgEntity | ZHCities/name |
| 1                     | Rotterdam     |
| 3                     | Den Haag      |

*domain**ZHCities**, nr of rows = 2*

## example, selecting all attributes

[`unit`](/unit "wikilink")<uint32>` BronData: `[`StorageName`](/StorageName "wikilink")` = "xxx.csv", `[`StorageType`](/StorageType "wikilink")` = "gdal.vect", `[`StorageReadOnly`](/StorageReadOnly "wikilink")` = "True";`

[`unit`](/unit "wikilink")<uint32>` AttrList := `[`SubItem_PropValues`](/SubItem_PropValues "wikilink")`(BronData, 'Name');`

[`unit`](/unit "wikilink")<uint32>` subset_base := `[`subset`](/subset "wikilink")`(BronData/conditie) `
`{`
`   `[`container`](/container "wikilink")` SelectedData := `[`for_each_nedv`](/For_each "wikilink")`(AttrList/name, 'BronData/' + AttrList/name + '[nr_OrgEntity]', ., string);`
`}`

[`unit`](/unit "wikilink")<uint32>` subset := subset_base, `[`using`](/using "wikilink")` = "subset_base/SelectedData";`

## see also

-   [select_unit](/select_unit "wikilink")
-   [select_data](/select_data "wikilink")