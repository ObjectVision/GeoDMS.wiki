---
title: GetMetricFactor
permalink: /GetMetricFactor/
---

*[Unit functions](/Unit_functions "wikilink") GetMetricFactor*

## syntax

-   GetMetricFactor(*valuesunit*)

## definition

GetMetricFactor(*valuesunit*) results in a float64 [data
item](/data_item "wikilink") with the **factor in the
[metric](/metric "wikilink")** of the *valuesunit*
[argument](/argument "wikilink").

## applies to

-   [argument](/argument "wikilink") *valuesunit* with Numeric or Point
    [value type](/value_type "wikilink")

## since version

5.44

## example

[`unit`](/unit "wikilink")<float32>`      ha           := 10000.0 * m * m; `
[`unit`](/unit "wikilink")<float32>`      per_ha       := 1.0 / ha;`
[`parameter`](/parameter "wikilink")<float64>` MetricFactor := `**`GetMetricFactor`**`(per_ha);`

*result: MetricFactor = 0.0001*

## see also

-   [PropValue](/PropValue "wikilink")