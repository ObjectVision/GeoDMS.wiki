---
title: Data item
permalink: /Data_item/
---

The [GeoDMS](/GeoDMS "wikilink") calculates and visualises data.
Therefore [tree items](/tree_item "wikilink") can to be configured,
referring to source data or calculation results. These items are called
**data items**.

From a technical perspective a data item is a reference to a [memory
array](https://en.wikipedia.org/wiki/Array_data_structure).

[StorageManagers](/StorageManager "wikilink") are used to read data from
[files](https://en.wikipedia.org/wiki/Computer_file) and
[databases](https://en.wikipedia.org/wiki/Database) into [memory
arrays](https://en.wikipedia.org/wiki/Array_data_structure) and to write
data from these arrays to files.

Small amounts of data, like [parameter](/parameter "wikilink") values or
class breaks of [Classifications](/Classification "wikilink"), are often
stored in [configuration files](/Configuration_File "wikilink").

Configure [expressions](/expression "wikilink") to calculate with data
items.

## types

Two types of data items are distinguished:

1.  [parameter](/parameter "wikilink")
2.  [attribute](/attribute "wikilink")

## multi-dimensional

Most data items are one-dimensional. The [GeoDMS](/GeoDMS "wikilink")
also supports the following multi-dimensional (spatial) datastructures:

1.  [point](/point "wikilink") data items: two-dimensional items with
    for each instance an X and an Y value.
2.  sequence of [point](/point "wikilink") data item: items with for
    each instance a non fixed number of coordinates, used for
    [arc](/arc "wikilink") and [polygon](/polygon "wikilink") data
    items.

Different [value types](/value_type "wikilink") and [composition
types](/Composition "wikilink") are used to configure multi-dimensional
data structures, see [units](/unit "wikilink").