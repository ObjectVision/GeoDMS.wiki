*[[Classify functions]] ClassifyNonzeroJenksFisher*

## syntax

- ClassifyNonzeroJenksFisher(*a*, *[[domain unit]]*)
- ClassifyNonzeroJenksFisher(*values*, *count*, *[[domain unit]]*)

The second form classifies a value-count table that was calculated before, with *values* and *count* the two [[subitem|sub items]] of a [[weeded_counts]] result. Use it when more than one result is derived from the same scan of *a*, since the [[calculation cache]] then calculates that scan once; the [[GeoDMS GUI]] uses it for the classification it generates for a map layer without a configured [[Classification]]. Below 4096 distinct values it gives the same class breaks as the two argument form; above it they can differ, because weeded_counts merges values that the two argument form counts separately.

## definition

ClassifyNonzeroJenksFisher(*a*, *domain unit*) results in a [[data item]] with class breaks, based on the method described in [[Fisher's Natural Breaks Classification complexity proof]].
The resulting [[values unit]] is the values unit of data item *a*, the resulting [[domain unit]] is the *domain unit* [[argument]].

- *a*: numeric data item to be classified
- *domain unit*: determining the number of class breaks.

This Nonzero version of this function classifies the positive and negative values separately. The value 0 is treated as a special value, it is a compulsory class break. The numbers of classes for the positive and the negative values, within the total number of classes, are chosen in a manner that minimizes the sum of the square deviations from the class means.

With 2 classes and data that contain negative values and the value 0, the class breaks are the minimum and 0: the negative values form the first class, and 0 shares the second class with the positive values.

## description

The Jenks Fisher classification method is a fast algorithm that results in breaks that minimize the sum of the square deviations from the class means, also known as natural breaks. The self-contained code with an example usage is:
[[CalcNaturalBreaks]]

The same function can also be applied from the [[GUI|GeoDMS GUI]] by requesting the Palette Editor of a map layer and activating the Classify > JenksFisher classification.

The ClassifyNonzeroJenksFisher results in a set of ClassBreaks that can be used in the [[classify]] function to classify a data item.

## applies to

- data item a with Numeric [[value type]]
- domain unit with value type from group CanBeDomainUnit

## since version

7.019; the form with *values* and *count* since 20.20.0

## example

```
attribute<nrPersons> classifyNZJfNrInh  (inh_4K) := ClassifyNonzeroJenksFisher(NrInh, inh_4K);
```

| **classifyNZJfNrInh** |
|--------------------:|
| **0**               |
| **2**               |
| **300**             |
| **750**             |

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

## see also

- [[ClassifyJenksFisher]]