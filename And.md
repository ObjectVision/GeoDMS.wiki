---
title: And
permalink: /And/
---

*[Logical functions](/Logical_functions "wikilink") and (&&)*

## syntax

-   and(*condition1* ,.., *conditionn*)
-   *condition1* && *condition2*

## definition

and(*condition1* ,.., *conditionn*) or *condition1* && *condition2*
combines two or more conditions and results in **true values if all
conditions are true** and in false values if any condition is false.

## applies to

-   *condition1..conditionn* [data items](/data_item "wikilink") with
    bool [value type](/value_type "wikilink")

## conditions

The conditions need to match with regard to their [domain
unit](/domain_unit "wikilink") or be void
([literals](https://en.wikipedia.org/wiki/Literal_(computer_programming))
or [parameters](/parameter "wikilink") can be combined with [data
items](/data_item "wikilink") of any [domain](/domain_unit "wikilink")).

## since version

5.15

## example

[`attribute`](/attribute "wikilink")<bool>` condA_and_condB (LDomain) := `**`and`**`(condA, condB);  `
[`attribute`](/attribute "wikilink")<bool>` condA_and_condB (LDomain) := condA `**`&&`**` condB;`

|       |       |           |                     |
|-------|-------|-----------|---------------------|
| condA | condB |           | **condA_and_condB** |
| False | False | **False** |                     |
| False | True  | **False** |                     |
| True  | False | **False** |                     |
| True  | True  | **True**  |                     |

*LDomain, nr of rows = 4*

## see also

-   [or](/or "wikilink") (\|\|)
-   [not](/not "wikilink") (!)