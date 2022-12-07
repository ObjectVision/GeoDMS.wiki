---
title: ClassifyJenksFisher
permalink: /ClassifyJenksFisher/
---

*[Classify functions](/Classify_functions "wikilink")
ClassifyJenksFisher*

## syntax

-   ClassifyJenksFisher(*a*, *[domain unit](/domain_unit "wikilink")*)

## definition

ClassifyJenksFisher(*a*, *[domain unit](/domain_unit "wikilink")*)
results in a [data item](/data_item "wikilink") with class breaks, based
on the method described in [Fisher's Natural Breaks Classification
complexity
proof](/Fisher's_Natural_Breaks_Classification_complexity_proof "wikilink").
The resulting [values unit](/values_unit "wikilink") is the [values
unit](/values_unit "wikilink") of [data item](/data_item "wikilink")
*a*, the resulting [domain unit](/domain_unit "wikilink") is the *domain
unit* [argument](/argument "wikilink").

-   *a*: numeric [data item](/data_item "wikilink") to be classified
-   *[domain unit](/domain_unit "wikilink")*: determining the number of
    class breaks.

## description

The [Jenks Fisher classification
method](/Fisher's_Natural_Breaks_Classification "wikilink"), is a fast
algorithm that results in breaks that minimize the sum of the square
deviations from the class means, also known as natural breaks. The self
contained code with an example usage is:
[CalcNaturalBreaksCode](/CalcNaturalBreaksCode "wikilink")

The same function can also be applied from the
[GUI](/GeoDMS_GUI "wikilink") by requesting the Palette Editor of a map
layer and activate the Classify \> JenksFisher classification (see also
the [User Guide](/User_Guide "wikilink")).

The ClassifyJenksFisher results in a set of ClassBreaks that can be used
in the [classify](/classify "wikilink") function to classify a [data
item](/data_item "wikilink").

## applies to

-   [data item](/data_item "wikilink") a with Numeric [value
    type](/value_type "wikilink")
-   [domain unit](/domain_unit "wikilink") with [value
    type](/value_type "wikilink") from group CanBeDomainUnit

## since version

7.019

## example

[`attribute`](/attribute "wikilink")<nrPersons>` classifyJfNrInh (inh_4K) := `**`ClassifyJenksFisher`**`(NrInh, inh_4K);`

|                     |
|---------------------|
| **classifyJfNrInh** |
| **0**               |
| **200**             |
| **550**             |
| **860**             |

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

see also
[ClassifyNonzeroJenksFisher](/ClassifyNonzeroJenksFisher "wikilink")