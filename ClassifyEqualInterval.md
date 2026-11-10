*[[Classify functions]] ClassifyEqualInterval*

## syntax

- ClassifyEqualInterval(*a*, *[[domain unit]]*)
- ClassifyEqualInterval(*values*, *count*, *[[domain unit]]*)

The second form classifies a value-count table that was calculated before, with *values* and *count* the two [[subitem|sub items]] of a [[weeded_counts]] result. Use it when more than one result is derived from the same scan of *a*, since the [[calculation cache]] then calculates that scan once; the [[GeoDMS GUI]] uses this form of [[ClassifyNonzeroJenksFisher]] for the classification it generates for a map layer without a configured [[Classification]]. Below 4096 distinct values it gives the same class breaks as the two argument form; above it they can differ, because weeded_counts merges values that the two argument form counts separately.

## definition

ClassifyEqualInterval(*a*, *domain unit*) results in a [[data item]] with **class breaks, based on an equal interval distribution of classes**. The resulting [[values unit]] is the values unit of data item *a*, the resulting domain unit is the *domain unit* [[argument]].

- *a*: numeric data item to be classified
- *domain unit*: determining the number of class breaks.

## description

An equal distribution of classes means the data item to be classified is split up in classes with, as far as possible, an equal interval size of each class.

The same function can also be applied from the [[GUI|GeoDMS GUI]], by requesting the Palette Editor of a map layer and activating the Classify > Equal Interval classification.

The ClassifyEqualInterval results in a set of ClassBreaks that can be used in the [[classify]] function to classify a data item.

## applies to

- data item *a* with Numeric value type
- *domain unit* with [[value type]] from group CanBeDomainUnit

## since version

7.019; the form with *values* and *count* since 20.20.0

## example

```
attribute<nrPersons> classifyEiNrInh (inh_4K) := ClassifyEqualInterval(NrInh, inh_4K);
```

| **classifyEiNrInh** |
|--------------------:|
| **0**               |
| **341**             |
| **683**             |
| **1025**            |

*Table inh_4K, nr of rows = 4*

| NrInh |
|------:|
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