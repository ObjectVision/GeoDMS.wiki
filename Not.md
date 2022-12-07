---
title: Not
permalink: /Not/
---

*[Logical functions](/Logical_functions "wikilink") not (!)*

## syntax

-   not(*condition*)
-   !*condition*

## definition

not(*condition*) or !*condition* results in **true values if *condition*
is false and vice versa**.

## applies to

-   condition [data item](/data_item "wikilink") with bool [value
    type](/value_type "wikilink")

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<bool>` notA (LDomain) := `**`not`**`(condA);`
[`attribute`](/attribute "wikilink")<bool>` notA (LDomain) := `**`!`**`condA;`

|       |           |          |
|-------|-----------|----------|
| condA |           | **notA** |
| False | **True**  |          |
| True  | **False** |          |

*DDomain, nr of rows = 2*

## see also

-   [and](/and "wikilink") (&&)
-   [or](/or "wikilink") (\|\|)