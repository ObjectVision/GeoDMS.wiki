---
title: SubTree PropValues
permalink: /SubTree_PropValues/
---

*[MetaScript functions](/MetaScript_functions "wikilink")
SubTree_PropValues*

## syntax

-   SubTree_PropValues(*item*, *property*)
-   SubTree_PropValues(*item*, *attribute*)

## definition

-   SubTree_PropValues(*item*, *property*) results in a new uint32
    [domain unit](/domain_unit "wikilink") with a string
    [attribute](/attribute "wikilink") containing the property values of
    the [subitems](/subitem "wikilink") of the *item*
    [argument](/argument "wikilink"). The name of this
    [attribute](/attribute "wikilink") is the name of the
    [property](/property "wikilink").
-   SubTree_PropValues(*item*, *attribute*) results in a new uint32
    [domain unit](/domain_unit "wikilink") with a set of string
    [attributes](/attribute "wikilink") containing multiple
    [property](/property "wikilink") values of the
    [subitems](/subitem "wikilink") of the *item*
    [argument](/argument "wikilink") . The names of the resulting
    [attributes](/attribute "wikilink") are the names of the
    [propertys](/property "wikilink").

## applies to

-   [argument](/argument "wikilink") [*item*](/tree_item "wikilink") can
    be any [tree item](/tree_item "wikilink").
-   [argument](/argument "wikilink") *[property](/property "wikilink")*
    needs to be a valid [property](/property "wikilink") name, the list
    of all [properties](/property "wikilink") can be found here.
-   [argument](/argument "wikilink")
    *[attribute](/attribute "wikilink")* needs to a string [data
    item](/data_item "wikilink").

## since version

7.103

## example

1\.

[`container`](/container "wikilink")` PropValueSource`
`{`
`   `[`parameter`](/parameter "wikilink")<string>` label                     : ['ABC'];`
`   `[`parameter`](/parameter "wikilink")<uint32>` sumNrInhabitants (ADomain): [2,5,3,2,0];`

`   `[`unit`](/unit "wikilink")<uint32>`  domainA: nrofrows = 9;`
`   `[`unit`](/unit "wikilink")<float64>` valuesB:= baseunit('b',float64);`
`   `[`container`](/container "wikilink")` sublevel`
`   {`
`      `[`attribute`](/attribute "wikilink")<uint32>` meanNrInhabitants(PropValueSource): [1,2,1,1,0];`
`   } `
`}`

[`unit`](/unit "wikilink")<uint32>` name := `**`SubTree_PropValues`**`(PropValueSource,'name'); `
[`unit`](/unit "wikilink")<uint32>` expr := `**`SubTree_PropValues`**`(PropValueSource,'Expr');`

2\.

[`unit`](/unit "wikilink")<uint32>` property : nrofrows = 2`
`{`
`   `[`parameter`](/parameter "wikilink")<string>` name: ['name','expr'];`
`}`

[`unit`](/unit "wikilink")<uint32>` name_and_expr := `**`SubTree_PropValues`**`(PropValueSource, property/name);`

|                   |
|-------------------|
| name              |
| label             |
| sumNrInhabitants  |
| domainA           |
| valuesB           |
| sublevel          |
| meanNrInhabitants |

*domain name, nr of rows = 6*

|                       |
|-----------------------|
| expr                  |
|                       |
|                       |
|                       |
| baseunit('b',float64) |
|                       |
|                       |

*domain expr, nr of rows = 6*

|                   |                       |
|-------------------|-----------------------|
| name              | expr                  |
| label             |                       |
| sumNrInhabitants  |                       |
| domainA           |                       |
| valuesB           | baseunit('b',float64) |
| sublevel          |                       |
| meanNrInhabitants |                       |

*domain name_and_expr, nr of rows = 6*

## see also

-   [PropValue](/PropValue "wikilink")
-   [SubItem PropValues](/SubItem_PropValues "wikilink")
-   [Inherited_PropValues](/Inherited_PropValues "wikilink")