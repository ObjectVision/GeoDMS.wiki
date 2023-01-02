---
title: Values unit
permalink: /Values_unit/
---

A values units describes how values of a data item need to be
interpreted. A values unit consists of:

1.  a **value type** (required) which need to correspond to the type of
    data values configured with this values unit. The value type of the
    values unit defines the data type, dimension and allowed range of
    values, see the [value type](/value_type "wikilink") table.
2.  a **[metric](/metric "wikilink")** (optional, advised for units
    describing quantities) defining how the values need to be
    interpreted semantically (in meters, seconds, etc.).

Values units describe [data items](/data_item "wikilink") with a similar
range of values. This makes these units suitable for the configuration
of a [default classification
scheme](/default_classification_scheme "wikilink") (cdf
[property](/property "wikilink")).

## types

Values units can be split up into:

1.  **[base units](/base_unit "wikilink")** : units for which the
    [metric](/metric "wikilink") is explicitly configured with the
    [BaseUnit](/BaseUnit "wikilink") function,
2.  **derived units** : units configured with
    [expressions](/expression "wikilink"), combining other
    [units](/unit "wikilink"), [parameters](/parameter "wikilink") and
    [literals](https://en.wikipedia.org/wiki/Literal_(computer_programming)).
    The [metric](/metric "wikilink") results from the configured
    [expression](/expression "wikilink").
3.  **[value types](/value_type "wikilink")**: [value
    types](/value_type "wikilink") can also be used als values unit. For
    [numerical](/numerical "wikilink") data, this is not advised as the
    [metric](/metric "wikilink") of values units is useful in
    interpreting your data and in preventing illogical calculations