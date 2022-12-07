---
title: Container
permalink: /Container/
---

## structure

A container is a structuring [tree item](/tree_item "wikilink"), not
being a [unit](/unit "wikilink") or [data item](/data_item "wikilink").

A container often has a role as a
[folder](https://en.wikipedia.org/wiki/Directory_(computing)#Folder_metaphor)
in a directory structure (although in a [GeoDMS](/GeoDMS "wikilink")
configuration also [units](/unit "wikilink") and [data
items](/data_item "wikilink") can contain subitems).

To configure a container use the keyword container, followed by it's
name (see example).

Curly brackets { and } are used to configure the subitems of a
container.

## instantiation

Containers are also used for [template](/template "wikilink")
instantiations.

To configure a container for a [case
instantiation](/case_instantiation "wikilink"), use the keyword
container, followed by it's name and as
[expression](/expression "wikilink") the name of the template with
between brackets the [case parameters](/Case_parameter "wikilink") (see
example 2).

## example

`1. Container SourceData`
`2. Container Yr2050 := AllocatieLandUse('yr2050');`

The first example indicates that this branche of the tree is used to
configure source data items, often read from external storages.

The second example is a [case
instantiation](/case_instantiation "wikilink"). The
[template](/template "wikilink") AllocatieLandUse is here instantiated
with one [case parameter](/case_parameter "wikilink"), a year
[parameter](/parameter "wikilink") as string.