---
title: DML
permalink: /DML/
---

*[Relational model versus Semantic
arrays](/Relational_model_versus_Semantic_arrays "wikilink") DML*

## introduction

In the relational model a [DML (data manipulation
language)](https://en.wikipedia.org/wiki/Data_manipulation_language) is
used to select, insert, update or delete data in a database.
[SQL](https://en.wikipedia.org/wiki/SQL) is one of the most used
[DML](https://en.wikipedia.org/wiki/Data_manipulation_language) (as well
as [DDL](https://en.wikipedia.org/wiki/Data_definition_language))
language.

The [GeoDMS](/GeoDMS "wikilink") modelling language is a [functional
programming
language](https://en.wikipedia.org/wiki/Functional_programming).
Programming is done with [expressions](/expression "wikilink") instead
of statements, avoiding changing-state and mutable data. The
[GeoDMS](/GeoDMS "wikilink") is also not meant to manage data in
external databases. Therefore there are no [GeoDMS](/GeoDMS "wikilink")
functions for SQL Insert, Update, Delete and Select Into Statements.

## SQL Select

The SQL Select is used to make selections of data from one or more
tables/views in a desired sequence. The SQL statement implicitly creates
a new view, which can be used as a table, with a subset of the records
of the original table(s)/view(s).

As the [GeoDMS](/GeoDMS "wikilink") works with semantic arrays, new
[domain units](/domain_unit "wikilink") need to be configured before the
[data items](/data_item "wikilink") can be configured. The
[GeoDMS](/GeoDMS "wikilink") has a set of relational functions:
[subset](/subset "wikilink"), [unique](/unique "wikilink"),
[combine](/combine "wikilink"), [union_unit](/union_unit "wikilink") and
[overlay](/overlay "wikilink") resulting in new [domain
units](/domain_unit "wikilink"). Except for the
[union_unit](/union_unit "wikilink") these functions result in mappings
towards the original [domain units](/domain_unit "wikilink") which can
be used to define the new [data items](/data_item "wikilink").

## examples

-   [Select ... From ...](/Select_..._From_... "wikilink")
-   [Select ... From ... Where
    ...](/Select_..._From_..._Where_... "wikilink")
-   [Select ... From ... Order
    By...](/Select_..._From_..._Order_By... "wikilink")
-   [Select ... From ... Where ... Order
    By...](/Select_..._From_..._Where_..._Order_By... "wikilink")
-   [Distinct](/Distinct "wikilink")
-   [Select ... From ... Group By
    ...](/Select_..._From_..._Group_By_... "wikilink")
-   [Select ... From ... Inner Join .... On
    ...](/Select_..._From_..._Inner_Join_...._On_... "wikilink")
-   [Select_From_Left_Right_Join_On](/Select_From_Left_Right_Join_On "wikilink")
-   [Select ... From ..., ... ](/Select_..._From_...,_... "wikilink")