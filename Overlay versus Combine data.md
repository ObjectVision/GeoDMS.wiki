---
title: Overlay versus Combine data
permalink: /Overlay_versus_Combine_data/
---

*[Configuration examples](/Configuration_examples "wikilink") Overlay
versus Combine_data*

## introduction

This script explains the difference between the
[overlay](/overlay "wikilink") and the
[combine_data](/combine_data "wikilink") operator.

The [overlay](/overlay "wikilink") operator makes values depending on
the occurence of a unique combination in multiple [data
items](/data_item "wikilink"). The [unique](/unique "wikilink") operator
on the UnionData [subitem](/subitem "wikilink") of the overlay result,
results in the set of unique occurences of combinations.

The [combine_data](/combine_data "wikilink") operator combines data
items and result in index number for the combined unit, the first
argument of the [combine](/combine "wikilink") function. This combined
unit combines two units and makes entries for each possible combination.

So the [overlay](/overlay "wikilink") function looks at the actual equal
combinations in the [data items](/data_item "wikilink"), where the
combine_data looks at all possible combinations.

## how to use

It is adviced to use the overlay function if the number of actual unique
combinations in the data is much less than the possible combinations
(for instance in determining the set of atomic regions in a land use
model).

Use the combine_data function if the number of possible combinations is
limited and you want to use the same [Visualisation
Styles](/Visualisation_Style "wikilink") and labels for the same
combinations.

## download

-   [configuration/data](https://www.geodms.nl/downloads/GeoDMS_Academy/concepts_overlay_versus_combine_data.zip)

## functions

-   [overlay](/overlay "wikilink")
-   [combine](/combine "wikilink")
-   [combine_data](/combine_data "wikilink")