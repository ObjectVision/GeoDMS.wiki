---
title: ValuesUnit
permalink: /ValuesUnit/
---

*[Unit functions](/Unit_functions "wikilink") ValuesUnit*

## concept

1.  [ValuesUnit](/values_unit "wikilink") is a [unit](/unit "wikilink")
    with as role to define the [value type](/value_type "wikilink") and
    [metric](/metric "wikilink") of the values of a [data
    item](/data_item "wikilink").
2.  ValuesUnit() is a function to get the ValuesUnit of an
    [attribute](/attribute "wikilink")

The next topics on this page describe the ValuesUnit() function.

## syntax

-   ValuesUnit(*a*)

## definition

ValuesUnit(*a*) results in a [unit](/unit "wikilink") with a reference
to the **[values unit](/values_unit "wikilink")** of
[attribute](/attribute "wikilink") *a*.

## since version

5.15

## example

`uint`<uint32>` RefADomain := `**`ValuesUnit`**`(A);`

## see also

-   [DomainUnit](/DomainUnit "wikilink")
-   [PropValue](/PropValue "wikilink")