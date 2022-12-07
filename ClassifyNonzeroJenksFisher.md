---
title: ClassifyNonzeroJenksFisher
permalink: /ClassifyNonzeroJenksFisher/
---

*[Classify functions](/Classify_functions "wikilink")
ClassifyNonzeroJenksFisher*

## syntax

-   ClassifyNonzeroJenksFisher(*a*, *[domain
    unit](/domain_unit "wikilink")*)

## definition

ClassifyNonzeroJenksFisher(*a*, *[domain
unit](/domain_unit "wikilink")*) results in a [data
item](/data_item "wikilink") with class breaks, based on the method
described in [Fisher's Natural Breaks Classification complexity
proof](/Fisher's_Natural_Breaks_Classification_complexity_proof "wikilink").
The resulting [values unit](/values_unit "wikilink") is the [values
unit](/values_unit "wikilink") of [data item](/data_item "wikilink")
*a*, the resulting [domain unit](/domain_unit "wikilink") is the *domain
unit* [argument](/argument "wikilink").

-   *a*: numeric [data item](/data_item "wikilink") to be classified
-   *[domain unit](/domain_unit "wikilink")*: determining the number of
    class breaks.

This Nonzero version of this function classifies the positive and
negative values separately. The value 0 is a treated as a special value,
it is a compulsory class break. The number of classes for the positive
and the negative values, within the total number of classes, are chosen
in a manner that minimalizes the sum of the square deviations from the
class means.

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

The ClassifyNonzeroJenksFisher results in a set of ClassBreaks that can
be used in the [classify](/classify "wikilink") function to classify a
[data item](/data_item "wikilink").

## applies to

-   [data item](/data_item "wikilink") a with Numeric [value
    type](/value_type "wikilink")
-   [domain unit](/domain_unit "wikilink") with [value
    type](/value_type "wikilink") from group CanBeDomainUnit

## since version

8.031

## example

[`attribute`](/attribute "wikilink")<nrPersons>` classifyNZJfNrInh (inh_4K) := `**`ClassifyNonzeroJenksFisher`**`(NrInh, inh_4K);`

|                       |
|-----------------------|
| **classifyNZJfNrInh** |
| **0**                 |
| **2**                 |
| **300**               |
| **750**               |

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

## seel also

-   [ClassifyJenksFisher](/ClassifyJenksFisher "wikilink")