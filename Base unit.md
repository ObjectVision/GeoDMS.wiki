---
title: Base unit
permalink: /Base_unit/
---

Base Units are root [units](/unit "wikilink") from which other
[units](/unit "wikilink") can be derived. In
[Physics](https://en.wikipedia.org/wiki/Physics) usually [SI
units](https://en.wikipedia.org/wiki/International_System_of_Units) are
used as base units. The [GeoDMS](/GeoDMS "wikilink") is also used in
other research areas, so also other base [units](/unit "wikilink") can
be configured, like monetary units (Euro, Dollar).

The following rules apply to the definition of base units:

-   If possible, use [SI
    units](https://en.wikipedia.org/wiki/International_System_of_Units)
    as base units,
-   See [naming conventions](/naming_conventions "wikilink") for advised
    names.
-   Use other base units like monetary units, nrInhabitants, nrHouses
    etc if it is relevant within your model to distinguish their
    quantities

BaseUnits are configured with the [BaseUnit](/BaseUnit "wikilink")
function.

## example

[`unit`](/unit "wikilink")<float32>` meter  := `[`BaseUnit`](/BaseUnit "wikilink")`('meter','float64');`
[`unit`](/unit "wikilink")<float64>` second := `[`BaseUnit`](/BaseUnit "wikilink")`('seconde','float64');`

In the examples two [values units](/values_unit "wikilink") are
configured as base units. The [value type](/value_type "wikilink") of
the first unit is float32, of the second float64.