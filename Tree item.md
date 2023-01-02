---
title: Tree item
permalink: /Tree_item/
---

## definition

All elements that occur in a configuration are called tree items. Four
types of tree items are distinguished:

-   [Unit](/Unit "wikilink")
-   [Data item](/Data_item "wikilink")
-   [Container](/Container "wikilink")
-   [Template](/Template "wikilink")

## name

Each tree item is configured with a keyword (unit, attribute, parameter,
container or template) and at least a
[name](/tree_item_name "wikilink").

## full name

Based on the hierarchical structure, a full name can be derived for each
tree item. This full name includes the
[name](/tree_item_name "wikilink") of the item and the
[name](/tree_item_name "wikilink") of all it's parents.

This full name is comparable to a full file path in a directory
structure.

## properties

Properties can be configured as relevant characteristics for an item. To
configure a property use:

\- A [colon (:)](https://en.wikipedia.org/wiki/Colon_(punctuation))
after the name of the item, before the first property.

\- [Commas (,)](https://en.wikipedia.org/wiki/Comma) as separators
between properties

## example

[`attribute`](/attribute "wikilink")<meter>` length (road) := `[`arc_length`](/arc_length "wikilink")`(geometry), descr = "length of the road";`

In the example an [attribute](/attribute "wikilink") tree item is
configured with as:

1.  [values unit](/values_unit "wikilink"): meter
2.  [name](/tree_item_name "wikilink"): length
3.  [domain unit](/domain_unit "wikilink"): road
4.  two [properties](/property "wikilink"), an expression:
    arc_length(geometry) and a description: length of the road.