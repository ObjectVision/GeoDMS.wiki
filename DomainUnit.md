---
title: DomainUnit
permalink: /DomainUnit/
---

*[Unit functions](/Unit_functions "wikilink") DomainUnit*

## concept

1.  [DomainUnit](/domain_unit "wikilink") is a [unit](/unit "wikilink")
    with as role to define an entity.
2.  DomainUnit() is a function to get the DomainUnit of an
    [attribute](/attribute "wikilink")

The next topics on this page describe the DomainUnit() function.

## syntax

-   DomainUnit(*a*)

## definition

DomainUnit(*a*) results in a [unit](/unit "wikilink") with a reference
to the **[domain unit](/domain_unit "wikilink")** of
[attribute](/attribute "wikilink") *a*.

## since version

5.15

## example

`uint`<uint32>` RefADomain := `**`DomainUnit`**`(A);`

## see also

-   [ValuesUnit](/ValuesUnit "wikilink")
-   [PropValue](/PropValue "wikilink")