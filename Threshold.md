---
title: Threshold
permalink: /Threshold/
---

*[discrete_alloc function](/Allocation_functions "wikilink"), argument
10: Threshold*

## definition

*Treshold* is the tenth [argument](/argument "wikilink") of the
discrete_alloc function.

Treshold is a [parameter](/parameter "wikilink") defining the **minimum
suitability value that a land use type should have to get allocated**.

The [values unit](/values_unit "wikilink") of this
[parameter](/parameter "wikilink") needs to match with the [values
unit](/values_unit "wikilink") of the [subitems](/subitem "wikilink") of
the SuitabilityMaps [argument](/argument "wikilink").

If a land unit has a suitability value less than the *Treshold* for all
land use types, this land unit will not be allocated.

The return value from the discrete_alloc function for this land unit
will be the value [Null](/Null "wikilink").

## applies to

[parameter](/parameter "wikilink") *Treshold* with [value
type](/value_type "wikilink"): int32

## since version

5.15

## example

[`parameter`](/parameter "wikilink")<EurM2>` treshold := 0[EurM2];`