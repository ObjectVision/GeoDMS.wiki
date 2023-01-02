---
title: Configuration Basics
permalink: /Configuration_Basics/
---

## getting acquainted

A part of a [GeoDMS](/GeoDMS "wikilink") configuration:

[`container`](/container "wikilink")` ExampleProject`
`{`
`   `[`container`](/container "wikilink")` Units`
`   {`
`       `[`unit`](/unit "wikilink")<float32>` m  := `[`BaseUnit`](/BaseUnit "wikilink")`('m', float32),  cdf  = "Classifications/M3K/Classes";`
`       `[`unit`](/unit "wikilink")<float32>` m2 := m `[`*`](/mul "wikilink")` m;`
`   }`
`   #`[`include`](/include "wikilink")` <Classifications.dms>`
`   `[`container`](/container "wikilink")` SourceData: Using = "Units"`
`   {`
`       `<span style="color:#008800">`// BAG is the registration of buildings and addresses in the Netherlands`</span>
`       `[`container`](/container "wikilink")` BAG`
`       {`
`           `[`unit`](/unit "wikilink")<uint32>` vbo: StorageName = "%SourceDataDir/BagSnapshot/20190101/vbo.fss"`
`           {`
`               `[`attribute`](/attribute "wikilink")<string>`   identificatie;`
`               `[`attribute`](/attribute "wikilink")<units/m2>` oppervlakte;`
`           }`
`       }`
`   }`
`}`

## hierarchical Structure

Each [GeoDMS](/GeoDMS "wikilink") configuration has a hierarchical
structure, used to [name](/tree_item_name "wikilink") items (called
[tree items](/tree_item "wikilink")) in a context, also known as
[NameSpace](/NameSpace "wikilink").

Curly bracket characters { and } introduce new levels, all elements
within these brackets are [subitems](/subitem "wikilink") of a higher
level item ([parent item](/parent_item "wikilink")).

The use of tabs to indicate the levels is not obligatory but strongly
advised. The convention is to position the brackets at the same level as
the parent item, [subitems](/subitem "wikilink") are positioned one tab
position to the right.

## keywords

In configurations we can find keywords:

<div style="column-count:3;-moz-column-count:3;-webkit-column-count:3">

-   [container](/container "wikilink")
-   [unit](/unit "wikilink")
-   [attribute](/attribute "wikilink")
-   [parameter](/parameter "wikilink")
-   [Include](/Include "wikilink")
-   [Using](/Using "wikilink")

</div>

Each item is configured with one of the first four keywords, a
[name](/tree_item_name "wikilink") and optionally one or more
[properties](/property "wikilink"). The definition of an item is ended
by a semicolon, unless the item has [subitems](/subitem "wikilink").

## comments

Two forward slashes(//) in a row indicates that the following text is
interpreted as comments (like the line : [BAG](/BAG "wikilink") is the
registration of buildings and addresses in the Netherlands in the
example).

To comment blocks with multiple lines, use /\* to start and \*/ to
finish a comment block.