---
title: PropValue
permalink: /PropValue/
---

*[Miscellaneous functions](/Miscellaneous_functions "wikilink")
PropValue*

## syntax

-   PropValue(*item*, *property*)

## definition

PropValue(*item*, *property*) results in a string
[parameter](/parameter "wikilink") with the **value** of the
***[property](/property "wikilink")*** [argument](/argument "wikilink")
for the [*item*](/tree_item "wikilink")
[argument](/argument "wikilink").

## applies to

*item* can be any [tree item](/tree_item "wikilink"), not being itself
or one of it's [subitems](/subitem "wikilink") (an invalid recursion
error is generated)

There is a list of all [properties](/property "wikilink").

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<meter>` A (ADomain) := B + C`
`,  descr = "A is the sum of B and C";`
`{`
`   `[`parameter`](/parameter "wikilink")<string>` name       := `**`PropValue`**`(A, 'name');       result = 'A'`
`   `[`parameter`](/parameter "wikilink")<string>` valuesunit := `**`PropValue`**`(A, 'ValuesUnit'); result = 'meter'`
`   `[`parameter`](/parameter "wikilink")<string>` expr       := `**`PropValue`**`(A, 'expr');       result = 'B + C'`
`   `[`parameter`](/parameter "wikilink")<string>` descr      := `**`PropValue`**`(A, 'descr);       result = 'A is the sum of B and C'`
`}`

## see also

-   [SubItem_PropValues](/SubItem_PropValues "wikilink")
-   [Inherited_PropValues](/Inherited_PropValues "wikilink")