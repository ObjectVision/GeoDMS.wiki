---
title: BaseUnit
permalink: /BaseUnit/
---

*[Unit functions](/Unit_functions "wikilink") BaseUnit*

## concept

1.  [BaseUnit](/base_unit "wikilink") is a type of [values
    unit](/values_unit "wikilink"), for which the
    [metric](/metric "wikilink") and [value
    type](/value_type "wikilink") are explicitly configured
2.  BaseUnit() is a function to configure a [values
    unit](/values_unit "wikilink") as [base unit](/base_unit "wikilink")

The next topics on this page describe the BaseUnit() function.

## syntax

-   BaseUnit(*metric*, *valuetype*)

## definition

BaseUnit(*metric*, *valuetype*) configures **[values
units](/values_unit "wikilink") as [base
units](/base_unit "wikilink")**, e.g. meter or second.

The [metric](/metric "wikilink") of the new [unit](/unit "wikilink") is
configured as first [argument](/argument "wikilink").

The [value type](/value_type "wikilink") of the new
[unit](/unit "wikilink") is configured as second
[argument](/argument "wikilink").

## applies to

-   [literal](https://en.wikipedia.org/wiki/Literal_(computer_programming))
    *[metric](/metric "wikilink")* as string value
-   *valuetype* with any [value type](/value_type "wikilink"), although
    usually only [value types](/value_type "wikilink") of the
    NumericGroup are used in base units.

## since version

5.15

## example

`container units`
`{`
`   `[`unit`](/unit "wikilink")<float32>` m  := `**`BaseUnit`**`('meter', float32);`
`   `[`unit`](/unit "wikilink")<float32>` m2 := m * m;`
`}`