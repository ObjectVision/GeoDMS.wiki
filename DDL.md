---
title: DDL
permalink: /DDL/
---

*[Relational model versus Semantic
arrays](/Relational_model_versus_Semantic_arrays "wikilink") DDL*

## introduction

In the relation model a [DDL (Data Definition
Language)](https://en.wikipedia.org/wiki/Data_definition_language) is
used to define, modify and delete database objects.
[SQL](https://en.wikipedia.org/wiki/SQL) is one of the most used [DDL
(Data Definition
Language)](https://en.wikipedia.org/wiki/Data_definition_language) (as
well as [DML (Data Manipulation
Language)](https://en.wikipedia.org/wiki/Data_manipulation_language)
language.

The [GeoDMS](/GeoDMS "wikilink") modelling language is a functional
programming language. In projects the data structure is defined in a
configuration and build up in memory each time a configuration is
loaded. Programming is done with [expressions](/expression "wikilink")
instead of statements, avoiding changing-state and mutable data. The
[GeoDMS](/GeoDMS "wikilink") is not meant to manage objects in external
databases. Therefore there are no [GeoDMS](/GeoDMS "wikilink") functions
for SQL Alter, Rename and Drop Statements.

## SQL Create Table

In SQL Create Table statements are used to define new tables. The Create
Table statement for the Building entity in our example (see next
figure):

[<File:Relation> example
building.png](/File:Relation_example_building.png "wikilink")

looks like this:

`Create Table Building(`
`   Id               Text Primary Key,`
`   ConstructionTear Integer,`
`   Footprint        Double`
`);`

This statement only creates the table with the three fields. It does not
add data to this table. Use [SQL](https://en.wikipedia.org/wiki/SQL)
Insert Into statements to add data to these tables.

## GeoDMS Domain Units

The SQL Create Table statement is, in [GeoDMS](/GeoDMS "wikilink")
terms, similar to defining a new [domain unit](/domain_unit "wikilink").
Defining such a unit in the [GeoDMS](/GeoDMS "wikilink") is usually
combined with reading/configuring the data. The data can be read from
multiple storage formats (see
[StorageManagers](/StorageManager "wikilink")), but for small amounts of
data also from the configuration. The following example presents the
configuration of the Building entity in the [GeoDMS](/GeoDMS "wikilink")
with it's [attributes](/attribute "wikilink") and data:

[`unit`](/unit "wikilink")<uint32>` Building: NrOfRows = 4`
`{`
`    `[`attribute`](/attribute "wikilink")<string>`     Id:               ['bui001','bui002','bui003','bui004'];`
`    `[`attribute`](/attribute "wikilink")<units/year>` ConstructionYear: [2010,2012,2015,2016];`
`    `[`attribute`](/attribute "wikilink")<units/m2>`   Footprint:        [100,300,250,150];`
`} `

The Building entity is configured as a unit32 [domain
unit](/domain_unit "wikilink"). As the data is read from the
configuration, the number of rows need to be configured.

Each field is configured as an [attribute](/attribute "wikilink"). These
[attributes](/attribute "wikilink") are mappings from the Building
[domain](/domain_unit "wikilink") towards other
[domain](/domain_unit "wikilink") (like the set of ConstructionYears).

The numeric attributes are not only configured with a data type
(Integer, Double etc), but with a more meaningful [values
unit](/values_unit "wikilink") like year or m2.

In the [GeoDMS](/GeoDMS "wikilink") [primary
keys](https://en.wikipedia.org/wiki/Relational_database#Primary_key) are
not explicitly configured.

### **Formatted tables**

The presented configuration structure with primary data configured
between square bracktes is not so user-friendly for editing tables, as
the data is not presented in a tabular structure to the editor. A more
editor friendly configuration of the same data is presented in the
following example:

[`unit`](/unit "wikilink")<uint32>` Building: NrOfRows = 4`
`{`
`    `[`attribute`](/attribute "wikilink")<string>`     id               := data/element/values[value(id(.) * data/nrAttr, data/element)];`
`    `[`attribute`](/attribute "wikilink")<units/year>` ConstructionYear := value(data/element/values[value(id(.) * data/nrAttr + 1, data/element)], units/year);`
`    `[`attribute`](/attribute "wikilink")<units/m2>`   Footprint        := value(data/element/values[value(id(.) * data/nrAttr + 2, data/element)], units/m2);`
`    `[`container`](/container "wikilink")` data`
`    {`
`        `[`parameter`](/parameter "wikilink")<uint32>` nrAttr := 3;`
`        `[`unit`](/unit "wikilink")<uint32>` element := Range(uint32, 0, nrAttr * #Building)`
`        {`
`            `[`attribute`](/attribute "wikilink")<string>` values: [`
`                 `<span style="color:#008800">`//   id  , ConstructionYear, Footprint`</span>`                `
`                 'bui001' , '2010' ,'100'`
`                ,'bui002' , '2012' ,'300'`
`                ,'bui003' , '2015' ,'250'`
`                ,'bui004' , '2016' ,'150'`
`            ];`
`        }`
`    }`
`}`

With this way of configuring, data can easily be edited as a table.