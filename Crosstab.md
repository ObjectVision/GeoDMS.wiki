---
title: Crosstab
permalink: /Crosstab/
---

*[Configuration examples](/Configuration_examples "wikilink") Crosstab*

## introduction

A [crosstab](https://en.wikipedia.org/wiki/Contingency_table) is a type
of table in a matrix format that displays the (multivariate) frequency
distribution of variables.

## example

### SourceData

|                  |                    |                     |               |          |
|------------------|--------------------|---------------------|---------------|----------|
| **districtname** | **nr_inhabitants** | **avg_temperature** | **statename** | **year** |
| RegA             | 100                | 17°                 | StateI        | 2000     |
| RegB             | 200                | 22°                 | StateII       | 2000     |
| RegC             | 150                | 25°                 | StateII       | 2000     |
| RegD             | 50                 | 13°                 | StateIII      | 2000     |
| ...              | ...                | ...                 | ...           | ...      |
| RegX             | 250                | 19°                 | StateV        | 2010     |

Assume this data is read from a .csv storage, the
[GeoDMS](/GeoDMS "wikilink") configuration would look like this:

[`unit`](/unit "wikilink")<uint32>` DistrictTimePeriod:`
`   `[`StorageName`](/StorageName "wikilink")`      =  "%SourceDataProjDir/districs.csv"`
`,  `[`StorageType`](/StorageType "wikilink")`      =  "gdal.vect"`
`,  `[`StorageReadOnly`](/StorageReadOnly "wikilink")`  = "True"`
`{`
`   `[`attribute`](/attribute "wikilink")<string>`          districtname;`
`   `[`attribute`](/attribute "wikilink")<nr_persons>`      nr_inhabitants;`
`   `[`attribute`](/attribute "wikilink")<degrees_celsius>` avg_temperature;`
`   `[`attribute`](/attribute "wikilink")<string>`          statename;`
`   `[`attribute`](/attribute "wikilink")<string>`          year;`
`}`

## result

A potential crosstab, based on the source data, could look like this
(each cell value is the sum of the number inhabitants for the state in
the indicated year) :

|                      |          |        |          |
|----------------------|----------|--------|----------|
| **statename / year** | **2000** | **..** | **2010** |
| StateI               | 500      | ...    | 800      |
| ..                   | ...      | ...    | ...      |
| StateV               | 250      | ...    | 230      |

## configuration steps

1\) First, if not yet configured, configure state and TimePeriod as
[domain units](/domain_unit "wikilink").

2\) Configure [relations](/relation "wikilink") from the
DistrictTimePeriod[domain](/domain_unit "wikilink") towards the
configured state and TimePeriod [domain units](/domain_unit "wikilink").
This results in two extra [attributes](/attribute "wikilink") in the
DistrictTimePeriod unit configuration:

[`unit`](/unit "wikilink")<uint32>` DistrictTimePeriod: ...`
`{`
`   ...`
`   `[`attribute`](/attribute "wikilink")<state>`      state_rel      := rlookup(statename, state/label);`
`   `[`attribute`](/attribute "wikilink")<TimePeriod>` TimePeriod_rel := rlookup(year,      TimePeriod/label);`
`}`

3\) Apply the [for_each](/for_each "wikilink") function on the
[domain](/domain_unit "wikilink") you would like to see as columns (in
the example TimePeriod).

In the [expression](/expression "wikilink") you aggregate the values
towards the [domain](/domain_unit "wikilink") used for the rows, with a
condition the data applies to the column values. The following examples
show the configuration for the:

*Sum of inhabitants per State and TimePeriod (see result table)* :

[`container`](/container "wikilink")` CrossTab_SumInhabitants :=`
`   for_each_nedv(`
`        TimePeriod/name`
`      ,'sum(`
`           DistrictTimePeriod/TimePeriod_rel == ' + string(id(TimePeriod)) +'[TimePeriod] `
`              ? DistrictTimePeriod/nr_inhabitants `
`              : 0[nr_persons]`
`         , DistrictTimePeriod/state_rel)'`
`      ,state`
`      ,nr_persons`
`);`

In which TimePeriod/name is a string [attribute](/attribute "wikilink")
with valid [tree item](/tree_item "wikilink") names for the TimePeriod
[domain unit](/domain_unit "wikilink"). In the sum the number of
inhabitants is applied if the condition on the TimePeriod is true, if
not the value 0 is summed. This works well for quantities, but not for
intensive variables like temperature. For these variables, use a missing
value indication (for instance 0 / 0) in stead of zero, see next
example:

*Mean Temperature per State and TimePeriod*

[`container`](/container "wikilink")` CrossTab_MeanTemperature :=`
`   for_each_nedv(`
`        TimePeriod/name`
`      ,'mean(`
`           DistrictTimePeriod/TimePeriod_rel == ' + string((id(TimePeriod)) +'[TimePeriod]`
`             ? DistrictTimePeriod/AverageTemperature `
`             : (0 / 0)[degrees_celsius]`
`         , DistrictTimePeriod/state_rel)'`
`      ,state`
`      ,degrees_celsius`
`);`