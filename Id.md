---
title: Id
permalink: /Id/
---

*[Relational functions](/Relational_functions "wikilink") id*

## syntax

-   id(*[domainunit](/domain_unit "wikilink")*)

## definition

id(*domainunit*) results in an [attribute](/attribute "wikilink") with
the [index numbers](/index_numbers "wikilink") of the [domain
unit](/domain_unit "wikilink") *domainunit*.

This *domainunit* argument is both [domain
unit](/domain_unit "wikilink") and [values
unit](/values_unit "wikilink") of the resulting
[attribute](/attribute "wikilink").

## description

An id(*domainunit*, [relation](/relation "wikilink")) function is not
implemented. Use the [cumulate](/cumulate "wikilink") function to
calculate [index numbers](/index_numbers "wikilink") per
[partitioning](/partitioning "wikilink").

## applies to

-   [unit](/unit "wikilink") with [value type](/value_type "wikilink")
    of the group CanBeDomainUnit

## since version

5.15

## example

[`unit`](/unit "wikilink")<uint32>` Region: `[`NrofRows`](/NrofRows "wikilink")` = 5;`
[`attribute`](/attribute "wikilink")<Region>` idRegion (Region) := `**`id`**`(Region);`

|              |
|--------------|
| **idRegion** |
| **0**        |
| **1**        |
| **2**        |
| **3**        |
| **4**        |

*domain Region, nr of rows = 5*