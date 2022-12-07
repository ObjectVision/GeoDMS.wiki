---
title: Aggregation example
permalink: /Aggregation_example/
---

*[Configuration examples](/Configuration_examples "wikilink"):
Aggregation*

## introduction

In modelling, data often need to be
[aggregated](https://en.wikipedia.org/wiki/Aggregate_function). This
example presents how to aggregate data with the
[GeoDMS](/GeoDMS "wikilink") from the [CBS](http://www.cbs.nl)
neighborhood level towards the municipality level.

## domain units and relation

An aggregation in [GeoDMS](/GeoDMS "wikilink") terms means data is
aggregated from a source [domain unit](/domain_unit "wikilink") to a
target [domain unit](/domain_unit "wikilink") (usually with less
entries).

To make the aggregation, a [relation](/relation "wikilink") is needed
that relates the source [domain](/domain_unit "wikilink") to the target
[domain](/domain_unit "wikilink").

*Example*

[`container`](/container "wikilink")` aggregation`
`{`
`   `[`container`](/container "wikilink")` units`
`   {`
`      `[`unit`](/unit "wikilink")<uint32>`  nr_inh := BaseUnit('inhabitant', uint32);`
`      `[`unit`](/unit "wikilink")<float32>` ratio  := float32(nr_inh) / float32(nr_inh);`
`      `[`unit`](/unit "wikilink")<float32>` perc   := 100f * ratio;`
`   }`
`   `[`unit`](/unit "wikilink")<uint32>` neighborhood`
`   :  `[`StorageName`](/StorageName "wikilink")`  = "%SourceDataDir%/CBS/2017/neighborhood"`
`   ,  `[`StorageType`](/StorageType "wikilink")`  = "gdal.vect"`
`  {`
`     `[`attribute`](/attribute "wikilink")<string>`       code;`
`     `[`attribute`](/attribute "wikilink")<units/nr_inh>` nr_inhabitants`
`     `[`attribute`](/attribute "wikilink")<units/perc>`   perc_0_14_yr;`

`      `<span style="color:#008800">`// defined(_def) variants used to set missing values to zero`</span>
`     `[`attribute`](/attribute "wikilink")<units/nr_inh>` nr_inhabitants_def := nr_inhabitants >= 0i ? nr_inhabitants[units/nr_inh] : 0[units/nr_inh] / 0;`
`     `[`attribute`](/attribute "wikilink")<units/perc>`   perc_0_14_yr_def   :=  (perc_0_14_yr >= 0i && perc_0_14_yr <= 100i) `
`           ? perc_0_14_yr[units/perc] `
`           : 0[units/perc] / 0f;`

`     `[`attribute`](/attribute "wikilink")<string>`       municipality_code := substr(neighborhood/code,0,5);`
`     `[`attribute`](/attribute "wikilink")<municipality>` municipality_rel  := rlookup(municipality_code, municipality/values);`
`  }`
`  `[`unit`](/unit "wikilink")<uint32>` municipality := unique(neighborhood/municipality_code)`
`  {`
`     `[`attribute`](/attribute "wikilink")<units/nr_inh>` sum_nr_inhabitants         := `**`sum`**`(neighborhood/nr_inhabitants_def , neighborhood/municipality_rel);`
`     `[`attribute`](/attribute "wikilink")<units/perc>`   mean_perc_0_14_yr          := `**`mean`**`(neighborhood/P_00_14_JR_DEF, neighborhood/municipality_rel);`
`     `[`attribute`](/attribute "wikilink")<units/perc>`   mean_weighted_perc_0_14_yr := `
`        `**`sum`**`(neighborhood/P_00_14_JR_DEF * float32(buurt/AANT_INW_DEF) , neighborhood/municipality_rel) / `**`sum`**`(float32(buurt/AANT_INW_DEF), neighborhood/municipality_rel);`
`  }`
`}`

## explanation

-   The [attributes](/attribute "wikilink") *nr_inhabitants* and
    *perc_0_14_yr* are aggregated from the neighborhood towards the
    municipality [domain](/domain_unit "wikilink").
-   For that reason a *municipality_rel* [relational
    attribute](/relation "wikilink") is configured with as [domain
    unit](/domain_unit "wikilink"): *neighborhood* and as [values
    unit](/values_unit "wikilink"): *municipality*. The data is
    calculated with the [rlookup](/rlookup "wikilink") function.
-   For the nr_inhabitants [attribute](/attribute "wikilink") the actual
    aggregation is configured with the [sum](/sum "wikilink") function,
    resulting in the *sum_nr_inhabitants*
    [attribute](/attribute "wikilink").
-   For the perc_0_14_yr [attribute](/attribute "wikilink") two
    aggregations are configured:

1.  *mean_perc_0_14_yr* : the aggregation is configured with the
    [mean](/mean "wikilink") function, resulting in the mean
    *perc_0_14_yr* [attribute](/attribute "wikilink") of all
    neighborhoods in a municipality.
2.  *mean_weighted_perc_0_14_yr*: the aggregation is configured with
    two [sum](/sum "wikilink") functions, resulting in the weighted mean
    *perc_0_14_yr* [attribute](/attribute "wikilink") of all
    neighborhoods in a municipality. The nr_inhabitants is used as
    weight.

## see also

In relational databases, SQL Group By statements are often used for
aggregations. See the example [Select ... From ... Group By
...](/Select_..._From_..._Group_By_... "wikilink") for more information.