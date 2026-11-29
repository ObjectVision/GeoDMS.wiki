Attributes are [[data items|data item]] referring to [arrays of data values](https://en.wikipedia.org/wiki/Array_data_structure).
Conceptually attributes are characteristics of an [entity](https://en.wiktionary.org/wiki/entity), think about a column in a table.

In the GeoDMS this means that each attribute belongs to such a table, the so-called [[domain unit]].

## syntax

```
attribute<values unit> name (domain unit) := expression;
```

An attribute definition starts with the keyword `attribute`, followed by its [[values unit]] between the less than (\<) and greater than (>) characters, its [[name|tree item name]], and its domain unit between normal brackets. An attribute is often given an [[expression]] after `:=`, but other [[properties|property]] can be configured as well. A [semicolon (;)](https://en.wikipedia.org/wiki/Semicolon) ends the definition.

## example

```
attribute<hectare> building (grid_500m) := residential + utility;
```

The example configures an attribute called building. The values are expressed in hectares, so hectare is configured as values unit.

The domain unit for this attribute is grid_500m, defining a grid with cells of 500 * 500 meter.

The attribute results are calculated with an expression, building is defined as the sum of residential and utility.

## an attribute without a domain

The domain unit between the brackets may be left out. The attribute then takes the nearest [[unit]] above it in the tree as its domain: its parent, when that is a unit, or else the first unit above the [[containers|container]] it is grouped in.

The search continues above a container, so a group of attributes on the domain of the unit can be written as:

```
unit<uint32> building: nrofrows = 1000
{
	attribute<float64> area := ...;

	container meta                        // groups attributes of building
	{
		attribute<string> name := ...;    // domain building, as if written (..)
		attribute<uint32> year := ...;
	}
}
```

When no unit is found above the attribute at all, it fails, with an error that names what was searched:

```
Cannot find Domain unit .: an attribute without a domain specification takes the nearest ancestor unit as its domain, but none of its ancestors is a unit (searched from /grp up to the configuration root)
```

Inside a [[template]] the search stops at the template itself: the attribute has no domain in the template body and finds one where the template is instantiated, above the instantiation.

A configuration written by the GeoDMS, such as the dictionary of an [[MMD]] storage, spells an attribute whose domain is the nearest unit above it with the dotted domain `(.)`, whatever the configuration it was written from said; read back, `(.)` binds to that same unit.
