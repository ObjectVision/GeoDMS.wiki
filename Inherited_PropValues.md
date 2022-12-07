---
title: Inherited PropValues
permalink: /Inherited_PropValues/
---

*[MetaScript functions](/MetaScript_functions "wikilink")
Inherited_PropValues*

## syntax

-   Inherited_PropValues(*item*, *property*)
-   Inherited_PropValues(*item*, *attribute*)

## definition

-   Inherited_PropValues(*item*, *property*) results in a new uint32
    [domain unit](/domain_unit "wikilink") with a string
    [attribute](/attribute "wikilink") containing the property values of
    the direct [subitems](/subitem "wikilink") of the *item*
    [argument](/argument "wikilink") and of all referred items in the
    namespace. The name of this [attribute](/attribute "wikilink") is
    the name of the [property](/property "wikilink").
-   Inherited_PropValues(*item*, *attribute*) results in a new uint32
    [domain unit](/domain_unit "wikilink") with a set of string
    [attributes](/attribute "wikilink") containing multiple
    [property](/property "wikilink") values of the direct
    [subitems](/subitem "wikilink") of the *item*
    [argument](/argument "wikilink") and of all referred items in the
    namespace. The names of the resulting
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

7.102

## example

1\.

[`unit`](/unit "wikilink")<uint32>` Region: nrofrows = 5;`
`{`
`   `[`attribute`](/attribute "wikilink")<uint32>` RegionNr         : [0,1,2,3,4];    `
`   `[`attribute`](/attribute "wikilink")<string>` MetaScriptName   : ['NH','ZH','UT','NB','GE']    `
`   `[`attribute`](/attribute "wikilink")<uint32>` sumNrInhabitants : [550,1025,300,200,0]    `
`   `[`attribute`](/attribute "wikilink")<string>` RegionLabel      : ['hs: Ams','hs: DB','hs: Ut','hs:DH',null]    `
`   `[`attribute`](/attribute "wikilink")<string>` RegionDescr      : ['Texel..Gooi','Carnaval','Dom',null,null] `
`}`
[`unit`](/unit "wikilink")<uint32>` PropValueSource := Region `
`{`
`   `[`parameter`](/parameter "wikilink")<string>` label            : ['ABC'];`
`   `[`parameter`](/parameter "wikilink")<uint32>` sumNrInhabitants : [2,5,3,2,0];`

`   `[`unit`](/unit "wikilink")<uint32>`      domainA: nrofrows = 9;`
`   `[`unit`](/unit "wikilink")<float64>`     valuesB := baseunit('b', float64);`

`   `[`container`](/container "wikilink")` sublevel`
`   {`
`      `[`attribute`](/attribute "wikilink")<uint32>` meanNrInhabitants (PropValueSource):[1,2,1,1,0];`
`   }`
`}`

[`unit`](/unit "wikilink")<uint32>` name := `**`Inherited_PropValues`**`(PropValueSource,'name'); `
[`unit`](/unit "wikilink")<uint32>` expr := `**`Inherited_PropValues`**`(PropValueSource,'expr'); `

2\.

[`unit`](/unit "wikilink")<uint32>` property : nrofrows = 2`
`{`
`   `[`parameter`](/parameter "wikilink")<string>` name: ['name','expr'];`
`}`
[`unit`](/unit "wikilink")<uint32>` name_and_expr := `**`Inherited_PropValues`**`(PropValueSource, property/name);`

|                  |
|------------------|
| name             |
| label            |
| sumNrInhabitants |
| domainA          |
| valuesB          |
| sublevel         |
| RegionNr         |
| MetaScriptName   |
| sumNrInhabitants |
| RegionLabel      |
| RegionDescr      |

*domain name, nr of rows = 10*

|                       |
|-----------------------|
| expr                  |
|                       |
|                       |
|                       |
| baseunit('b',float64) |
|                       |
|                       |
|                       |
|                       |
|                       |
|                       |

*domain expr, nr of rows = 10*

|                  |                       |
|------------------|-----------------------|
| name             | expr                  |
| label            |                       |
| sumNrInhabitants |                       |
| domainA          |                       |
| valuesB          | baseunit('b',float64) |
| sublevel         |                       |
| RegionNr         |                       |
| MetaScriptName   |                       |
| sumNrInhabitants |                       |
| RegionLabel      |                       |
| RegionDescr      |                       |

*domain name_and_expr, nr of rows = 10*

## See Also

-   [PropValue](/PropValue "wikilink")
-   [SubItem_PropValues](/SubItem_PropValues "wikilink")
-   [SubTree_PropValues](/SubTree_PropValues "wikilink")