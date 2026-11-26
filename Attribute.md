Attributes are [[data items|data item]] referring to [arrays of data values](https://en.wikipedia.org/wiki/Array_data_structure).
Conceptually attributes are characteristics of an [entity](https://en.wiktionary.org/wiki/entity), think about a column in a table.

In the GeoDMS this means that each attribute belongs to such a table, the so-called [[domain unit]].

## syntax

- Start with the keyword: **attribute**
- Configure between the less than (\<) and greater than (>) characters its [[values unit]].
- Next configure the [[name|tree item name]] of the attribute.
- Configure between normal brackets its domain unit.
- For attributes often [[expressions|expression]] are configured, but also other [[properties|property]] can be configured.
- To finalize the definition of an item, configure a [semicolon (;)](https://en.wikipedia.org/wiki/Semicolon) character.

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
