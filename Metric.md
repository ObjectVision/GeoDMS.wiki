---
title: Metric
permalink: /Metric/
---

Metric in the [GeoDMS](/GeoDMS "wikilink") relates to the units of
[measurement known from
Physics](https://en.wikipedia.org/wiki/Unit_of_measurement). The
[International System of Units
(SI)](https://en.wikipedia.org/wiki/International_System_of_Units)
comprises a coherent system built around seven base units, an
indeterminate number of unnamed coherent derived units, and a set of
prefixes that act as decimal-based multipliers.

[Values Units](/values_unit "wikilink") in the
[GeoDMS](/GeoDMS "wikilink") can be configured as [base
unit](/base_unit "wikilink") or [derived unit](/derived_unit "wikilink")
by using [expressions](/expression "wikilink"). The metric of the unit
is derived from the configured [expression](/expression "wikilink") and
is presented in the [GeoDMS GUI](/GeoDMS_GUI "wikilink") \> Detail Pages
\> General. In calculations with [data items](/data_item "wikilink"),
base units and derived units can be used in the same manner.

The metric is useful to inform how values of [data
items](/data_item "wikilink") need to be interpreted, but also to check
inconsistencies in calculations.

For example, a [data item](/data_item "wikilink") expressed in meters
can not meaningfully be summed with a [data item](/data_item "wikilink")
expressed in seconds. This also apply to another [data
item](/data_item "wikilink") expressed in kilometers, although this item
could be summed with the [data item](/data_item "wikilink") expressed in
meters, if it was first divided by 1.000 meter per kilometer. For [data
items](/data_item "wikilink") defining quantities it is strongly advised
(although not obligatory) to configure
[expressions](/expression "wikilink") for [units](/unit "wikilink"),
resulting in a metric. Although considered a little new in the
beginning, it is key function of the [GeoDMS](/GeoDMS "wikilink") to
manage and check the metric of (in between) results. Consistency in
dealing with the metric of units in calculations is a key issue in good
modeling.

## without metric

Except from [data items](/data_item "wikilink") describing quantities,
the [GeoDMS](/GeoDMS "wikilink") also supports data items with [index
numbers](/index_numbers "wikilink"), numeric codes, string values or
booleans. These [data items](/data_item "wikilink") also need [values
units](/values_unit "wikilink"), but usually no metric. For these units
there are two options:

Example 1: Explicitly configured [values unit](/values_unit "wikilink")

` `[`unit`](/unit "wikilink")<uint32>`        CityCode: `[`cdf`](/cdf "wikilink")` = "ProvinceClass/ClassBreaks"`
` `[`attribute`](/attribute "wikilink")<CityCode>` DutchCityCodes (City);`

Example 2: Value type as [values unit](/values_unit "wikilink")

[`attribute`](/attribute "wikilink")<string>` Name (City);`

In the first example, a [values unit](/values_unit "wikilink") is
configured explicitly, without an [expression](/expression "wikilink").
This option is useful if, although the unit has no metric, it is still
relevant to configure the unit because of other relevant properties. In
the example a [cdf](/cdf "wikilink") [property](/property "wikilink") is
configured for the [values unit](/values_unit "wikilink"), see also
classifications.

In the second example, a [value type](/value_type "wikilink") is used
directly as [values unit](/values_unit "wikilink"). This option is
advised if there is no need to configure a [values
unit](/values_unit "wikilink") explicitly as it contains no relevant
characteristics. Boolean and string items are often configured this way.