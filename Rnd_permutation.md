---
title: Rnd permutation
permalink: /Rnd_permutation/
---

*[Miscellaneous functions](/Miscellaneous_functions "wikilink")
rnd_permutation*

## syntax

-   rnd_permutation(*seed*, *domainunit*)

## definition

rnd_permutation(*seed*, *domainunit*) results in a **random
[permutation](https://en.wikipedia.org/wiki/Permutation)** of the [index
numbers](/index_numbers "wikilink") of the *domainunit*
[argument](/argument "wikilink") with the following arguments:

-   a *seed* with a unique number; using the same *seed* results in the
    same random order;
-   unit *domainunit*, the [domain unit](/domain_unit "wikilink") for
    which the permutation is made;

## applies to

-   [data item](/data_item "wikilink") *seed* with uint32 [value
    type](/value_type "wikilink")
-   [unit](/unit "wikilink") *domainunit* with [value
    type](/value_type "wikilink") from the group CanBeDomainUnit

## since version

5.68

## example

[`attribute`](/attribute "wikilink")<float32>` rand_order (ADomain) := `**`rnd_permutation`**`(0, ADomain);`

|                |
|----------------|
| **rand_order** |
| **1**          |
| **0**          |
| **3**          |
| **4**          |
| **2**          |

*ADomain, nr of rows = 5*

## see also

-   [rnd_uniform](/rnd_uniform "wikilink")