---
title: ClassifyEqualInterval
permalink: /ClassifyEqualInterval/
---

*[Classify functions](/Classify_functions "wikilink")
ClassifyEqualInterval*

## syntax

-   ClassifyEqualInterval(*a*, *[domain unit](/domain_unit "wikilink")*)

## definition

ClassifyEqualInterval(*a*, *[domain unit](/domain_unit "wikilink")*)
results in a [data item](/data_item "wikilink") with **class breaks,
based on a equal interval distribution of classes**. The resulting
[values unit](/values_unit "wikilink") is the [values
unit](/values_unit "wikilink") of [data item](/data_item "wikilink")
*a*, the resulting [domain unit](/domain_unit "wikilink") is the*[domain
unit](/domain_unit "wikilink")* [argument](/argument "wikilink").

-   *a*: numeric [data item](/data_item "wikilink") to be classified
-   *domain unit*: determining the number of class breaks.

## description

An equal distribution of classes means the [data
item](/data_item "wikilink") to be classified is split up in classes
with, as far as possible, an equal interval size of each class.

The same function can also be applied from the
[GUI](/GeoDMS_GUI "wikilink"), by requesting the Palette Editor of a map
layer and activate the Classify \> Equal Interval classification (see
also the [User Guide](/User_Guide "wikilink")).

The ClassifyEqualInterval results in a set of ClassBreaks that can be
used in the [classify](/classify "wikilink") function to classify a
[data item](/data_item "wikilink").

## applies to

-   [data item](/data_item "wikilink") *a* with Numeric value type
-   *[domain unit](/domain_unit "wikilink")* with [value
    type](/value_type "wikilink") from group CanBeDomainUnit

## since version

7.019

## example

[`attribute`](/attribute "wikilink")<nrPersons>` classifyEiNrInh (inh_4K) := `**`ClassifyEqualInterval`**`(NrInh, inh_4K);`

|                     |
|---------------------|
| **classifyEiNrInh** |
| **0**               |
| **341**             |
| **683**             |
| **1025**            |

*Table inh_4K, nr of rows = 4*

|       |
|-------|
| NrInh |
| 550   |
| 1025  |
| 300   |
| 200   |
| 0     |
| null  |
| 300   |
| 2     |
| 20    |
| 55    |
| 860   |
| 1025  |
| 1025  |
| 100   |
| 750   |

*Table District, nr of rows = 15*