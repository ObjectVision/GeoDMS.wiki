---
title: Convert
permalink: /Convert/
---

*[Conversion functions](/Conversion_functions "wikilink") convert*

## definition

The convert function is a synonym for the [value](/value "wikilink")
function.

## convert versus value function

The [value](/value "wikilink") function is usually used to define
[values units](/values_unit "wikilink") for new [data
items](/data_item "wikilink"), the convert function to convert [data
items](/data_item "wikilink") between related [values
units](/values_unit "wikilink").

The concept of 'related' is in development. At the moment the convert
function can be used to convert

-   related values units (like miles to meters) if based on the same
    [base units](/base_unit "wikilink")
-   GDAL/PROJ4 reprojections for known projections

For future use also affine translations like conversions from degrees
Celsius to Fahrenheit can be added to the convert function.

The convert function should not be used to convert [data
items](/data_item "wikilink") with [values
units](/values_unit "wikilink") of unrelated
[metric](/metric "wikilink"), for instance to convert meters to second.
Use an [expression](/expression "wikilink") with an explicit
multiplication factor (for instance 1 second per meter) for this
purpose.