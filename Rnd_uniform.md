---
title: Rnd uniform
permalink: /Rnd_uniform/
---

*[Miscellaneous functions](/Miscellaneous_functions "wikilink")
rnd_uniform*

## syntax

-   rnd_uniform(*seed*, *domainunit*, *valuesrange*)

## definition

rnd_uniform(*seed*, *domainunit*, *valuesrange*) results in a [data
item](/data_item "wikilink") with **pseudo random values** and with the
following [arguments](/argument "wikilink"):

-   a random *seed* with a unique number; using the same random seed
    results in the same random values;
-   the *domainunit* of the resulting [data
    item](/data_item "wikilink");
-   the *valuesrange* determines the range of possible values. Use the
    [range](/range "wikilink") function to configure this range.

## applies to

[data item](/data_item "wikilink") *seed* with uint32 [value
type](/value_type "wikilink") [unit](/unit "wikilink") *domainunit* with
[value type](/value_type "wikilink") from the group CanBeDomainUnit

## conditions

The [values unit](/values_unit "wikilink") of the resulting [data
item](/data_item "wikilink") and of the *valuesrange* must match.

## since version

5.15

## example

[`attribute`](/attribute "wikilink")` `<float32>` rand (ADomain) := `**`rnd_uniform`**`(0, ADomain, range(float32, 0f, 1f));`

|              |
|--------------|
| **rand**     |
| **0.719643** |
| **0.781171** |
| **0.974884** |
| **0.446728** |
| **0.087888** |

*ADomain, nr of rows = 5*

## see also

-   [rnd_permutation](/rnd_permutation "wikilink")