---
title: Module 1a: Learning the basic concepts of GeoDMS, naming items and namespaces
permalink: /Module_1a:_Learning_the_basic_concepts_of_GeoDMS,_naming_items_and_namespaces/
---

__NOTOC__

[<File:Academy.png>](/File:Academy.png "wikilink")
[<File:Name.png>](/File:Name.png "wikilink")

*learning objective: learning how to name items in the GeoDMS and
understanding namespaces*

## modelling elements

In programming languages variables are often indiced A, B, C,... I.

In a spreadsheet cells are indiced by a row and column names, for
instance cell: A1.

Naming your modelling elements in such a way, with abstract,
non-meaningful characters is simple and works for small models. When
models get larger, this is less suitable for understanding, maintaining
and sharing your model..

In the [GeoDMS](/GeoDMS "wikilink"), which focusses on transparent
modelling, we try to solve this in two ways:

-   [Tree item naming](/Tree_item_name "wikilink")
-   Using [a NameSpace](/NameSpace "wikilink") structure

## tree item names

The [GeoDMS](/GeoDMS "wikilink") syntax supports and we advice to use
clear, meaningful and unambiguous [tree item
names](/Tree_item_name "wikilink") of [items](/Tree_item "wikilink") in
your model.

An [attribute](/attribute "wikilink") with the number of inhabitants of
a region should be named *inhabitants* or *nr_inhabitants* and not only
the name *i* of *vari*.

The following syntax rules apply for [tree item](/tree_item "wikilink")
names:

1.  may only contain **(alpha)numeric** characters and **underscores**
2.  may **not** **start** with a **numeric** character

The syntax rules are required, most other advices with regard to [tree
item names](/Tree_item_name "wikilink") are
[conventions](/Naming_conventions "wikilink").

*Reading tip: for more information see the page: [naming
conventions](/naming_conventions "wikilink")*

## NameSpace

In the previous paragraph we mentioned an
[attribute](/attribute "wikilink"): *nr_inhabitants*. Such an
[attribute](/attribute "wikilink") needs to be interpreted in a certain
context.

Does it apply to the number of inhabitants of a country or region, for a
specific year, for the actual situation or for a modelled scenario, etc?

Space, time, and scenario are amongst others, potential relevant
modelling dimensions. If they are relevant in the context of your model,
they should become part or the full name of a tree item.

The full name of a [tree item](/tree_item "wikilink") is the name of the
item itself and all its parents. This full name should consist of all
relevant aspects to interpret the [tree item.](/Tree_item "wikilink")

The NameSpace concept in the [GeoDMS](/GeoDMS "wikilink") relates to
this idea of context. A set of [parent items](/Parent_item "wikilink")
defines a certain context. Within this context, names need to be clear
and unique, but should not redundantly contain information already
defined by the parents.

This NameSpace is relevant in how items refer to each other. Within the
same context ([subitems](/Subitem "wikilink") of the same [parent
item](/parent_item "wikilink")), items that refer to other items, in
that context, it is sufficient to only use the name.

If an item refers to another item in another context, the relevant part
of the context (relevant parents names) need to be added in the
reference.

*Reading tip: for more information on how items can refer to other items
see the page: [NameSpace](/NameSpace "wikilink")*

## try it yourself!

In this exercise, you will learn how to [name tree
items](/Tree_item_name "wikilink") and how to refer to other [tree
items](/Tree_item_name "wikilink").

-   Download the project
    [here](https://www.geodms.nl/downloads/GeoDMS_Academy/basics_naming_items.zip)
    and unzip the downloaded project file to a projDir like
    C:/prj/GeoDMSAcadamy.
-   Open the file *exercise.dms* (in the cfg subfolder of your
    downloaded project) with the [GeoDMS GUI.](/GeoDMS_GUI "wikilink")
-   Try to open items in the [GeoDMS GUI](/GeoDMS_GUI "wikilink") in the
    Results -> province container, you see items in red indicating
    errors. These errors are made on purpose !

The errors result from the fact that some items refer to other items
that can not be found.

In this exercise we ask you to solve the following issues in this
configuration file:

1.  The [tree item names](/Tree_item_name "wikilink") in the
    configuration do not always correspond with the [naming
    conventions](/naming_conventions "wikilink") of the
    [GeoDMS](/GeoDMS "wikilink"). Try to solve these naming issues.
2.  The red items need to be solved by referring to the correct [tree
    items names](/Tree_item_name "wikilink"). Try to solve these issues.

First try to figure it out yourself. The configuration with the results
is also available in the downloaded project, just open the *result.dms*
file with the [GeoDMS GUI](/GeoDMS_GUI "wikilink") in the cfg subfolder
of your downloaded project.

The result configuration shows an example (and an alternative) for a
working implementation, according to the [Naming
conventions](/Naming_conventions "wikilink"). Other solutions are also
possible.

------------------------------------------------------------------------

[Go to **previous** module: Module 1: Learning the basic concepts of
GeoDMS](/Module_1:_Learning_the_basic_concepts_of_GeoDMS "wikilink")

[Go to **next** module: Module 1b: Learning the basic concepts of
GeoDMS, understanding
units](/Module_1b:_Learning_the_basic_concepts_of_GeoDMS,_understanding_units "wikilink")