---
title: Unit
permalink: /Unit/
---

## data items and units

The [GeoDMS](/GeoDMS "wikilink") calculates with [data
items](/data_item "wikilink"). A [data item](/data_item "wikilink")
represents a mapping between a [domain unit](/domain_unit "wikilink")
set and a value set. These sets are represented in the
[GeoDMS](/GeoDMS "wikilink") by unit items. For configured [data
items](/data_item "wikilink"), the [domain
unit](/domain_unit "wikilink") ([attribute](/attribute "wikilink") only)
and [values unit](/values_unit "wikilink") need to be configured
explicitly. The units are used to [check
consistencies](/Unit_metric_consistency "wikilink") in calculations.
[Unit consistency checks](/Unit_metric_consistency "wikilink") are an
important feature of the [GeoDMS](/GeoDMS "wikilink") to improve the
quality of models, as modelling errors are often related with incorrect
use of units and related conversion factors. See also
<http://en.wikipedia.org/wiki/Units_conversion_by_factor-label>.

For each [operator/function](/Operators_and_functions "wikilink") is
defined if data of different units can be combined in a meaningful way.
The [add](/add "wikilink") operator can e.g. not meaningfully combine
values expressed in meters with values expressed in seconds. These
values can however be meaningfully combined with the
[divide](/div "wikilink") operator, resulting in a velocity attribute
with values expressed in meter per second. More information on this
topic can be found on the page [dimensional
analysis](/wikipedia:Dimensional_analysis "wikilink").

## syntax

Each unit is configured with the key word: unit. The [value
type](/value_type "wikilink") is indicated between the less than (\<)
and greater than (>) characters, followed by the
[name](/tree_item_name "wikilink") of the unit.

## roles

A [GeoDMS](/GeoDMS "wikilink") unit can have two roles:

1.  [domain unit](/domain_unit "wikilink")
2.  [values unit](/values_unit "wikilink")

This is similar to links forming a network by having an origin node and
a destination node. The [domain unit](/domain_unit "wikilink") specifies
the source of the mapping (entity) represented by a [data
item](/data_item "wikilink"). The [domain unit](/domain_unit "wikilink")
must be countable with a defined range (i.e. integer or a 2D rectangular
integer rasterpointset or void). The [values
unit](/values_unit "wikilink") indicates in which value type and metric
the values of a data items are expressed. 2D values (points, lines,
polygons) can be a Projection, i.e. two affine translation of a basic
coordinate System.

It is important to understand that the same unit can have multiple roles
in one configuration. Assume we have a set of houses and a set of
regions. The [domain units](/domain_unit "wikilink") house and region
are configured, indicating the number of elements and order for the
attributes of these domains. If we make a
[relation](/relation "wikilink") which defines for each house in which
region it is located, this would result in an attribute with as [domain
unit](/domain_unit "wikilink") house and as [values
unit](/values_unit "wikilink"): region. So the unit region is used for
both roles.

## element types

Elements can be

-   one-dimensional
-   two-dimensional
-   a single value
-   sequence of values

The values can be (un)signed, integer or float, or text-string
(implemented as a sequence of characters).

Each element has a [value type](/value_type "wikilink") that determines
how its value(s) is/are represented in memory and which determines its
minimum and maximum value and its granularity. [Operators and
functions](/Operators_and_functions "wikilink") are implemented to
operate on [data items](/data_item "wikilink") of (combinations of)
[value types](/value_type "wikilink").

Usually, different combinations are dealt with by different
instantiations of an
[operator/function](/Operators_and_functions "wikilink"), to avoid time
on processing value type conversion or larger than required
memory-footprints. With [conversion
functions](/conversion_functions "wikilink"), [data
items](/data_item "wikilink") can be converted to other [values
units](/values_unit "wikilink") and [value
types](/Value_Type "wikilink").