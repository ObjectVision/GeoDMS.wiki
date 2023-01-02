---
title: Unique Values
permalink: /Unique_Values/
---

*[Configuration examples](/Configuration_examples "wikilink") Unique
Values*

## introduction

This example shows how to read data from a .csv file and make a [domain
unit](/domain_unit "wikilink") with the unique values of an
[attribute](/attribute "wikilink")

## example

[`container`](/container "wikilink")` SourceData`
`{`
`   `[`unit`](/unit "wikilink")<uint32>` indicators`
`   : `[`StorageName`](/StorageName "wikilink")`     = "%SourceDataProjDir%/Indicators/datapacakage.csv"`
`   , `[`StorageType`](/StorageType "wikilink")`     = "gdal.vect"`
`   , `[`StorageReadOnly`](/StorageReadOnly "wikilink")` = "True"`
`   {`
`      `[`attribute`](/attribute "wikilink")<string>`           HeatOption; `<span style="color:#008800">`// HeatOption must be an attribute in the csv file `</span>
`      `[`attribute`](/attribute "wikilink")<HeatOptionUnique>` HeatOptionUnique_rel := `[`rlookup`](/rlookup "wikilink")`(HeatOption, HeatOptionUnique/values);`
`   }`
`   `
`   `[`unit`](/unit "wikilink")<uint32>` HeatOptionUnique := `[`unique`](/unique "wikilink")`(indicators/HeatOption)`
`   {`
`      `[`attribute`](/attribute "wikilink")<uint32>` number := `[`pcount`](/pcount "wikilink")`(indicators/HeatOptionUnique_rel);`
`   }`
`}`