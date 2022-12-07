---
title: ClassifyUniqueValues
permalink: /ClassifyUniqueValues/
---

*[Classify functions](/Classify_functions "wikilink")
ClassifyUniqueValues*

## syntax

-   ClassifyUniqueValues(*a*, *domain unit*)

## definition

ClassifyUniqueValues(*a*, *domain unit*) results in a [data
item](/data_item "wikilink") with class breaks, based on the **unique
values** occurring in the [data item](/data_item "wikilink") *a*. The
resulting [values unit](/values_unit "wikilink") is the [values
unit](/values_unit "wikilink") of [data item](/data_item "wikilink")
*a*, the resulting [domain unit](/domain_unit "wikilink") is the [domain
unit](/domain_unit "wikilink") [argument](/argument "wikilink").

-   *a*: numeric [data item](/data_item "wikilink") to be classified
-   *domain unit*: determining the number of class breaks.

## description

The ClassifyUniqueValues function results in a number of class breaks,
based on the number of rows of the *[domain
unit](/domain_unit "wikilink")* [argument](/argument "wikilink"). If the
[data item](/data_item "wikilink") to be classified contains more unique
values than this number, the resulting set of cut off by this number. If
the [data item](/data_item "wikilink") to be classified contains less
unique values, the resulting [data item](/data_item "wikilink") is
completed up with repeating the highest unique value.

To create a new [domain unit](/domain_unit "wikilink") with all unique
values occurring in the original data set once, use the
[unique](/unique "wikilink") function.

This [unique](/unique "wikilink") function works similar to the
[unique](/unique "wikilink") values function in the
[GUI](/GeoDMS_GUI "wikilink") which can be applied by requesting the
Palette Editor of a map layer and activate the Classify \> Unique values
classification (see also the [User Guide](/User_Guide "wikilink")).

## applies to

-   [data item](/data_item "wikilink") *a* with Numeric value type
-   *[domain unit](/domain_unit "wikilink")* with [value
    type](/value_type "wikilink") from group CanBeDomainUnit

## since version

7.019

## example

[`attribute`](/attribute "wikilink")<nrPersons>` classifyUvNrInh (inh_4K) := `**`ClassifyUniqueValues`**`(NrInh, inh_4K);`

|                     |
|---------------------|
| **classifyUvNrInh** |
| **0**               |
| **2**               |
| **20**              |
| **55**              |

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