---
title: Connected parts
permalink: /Connected_parts/
---

*[Network functions](/Network_functions "wikilink") connected_parts*

## syntax

-   connected_parts(*F1*, *F2*)

## definition

The connected_parts function is used to find out**how many connected
(sub)networks exist** in a set of
[links](https://en.wikipedia.org/wiki/Network_topology)

connected_parts(*F1*, *F2*) results in a new [domain
unit](/domain_unit "wikilink") with a as [subitem](/subitem "wikilink")
the [attribute](/attribute "wikilink"): Partnr.

The arguments *F1* and *F2* are the [relations](/relation "wikilink")
towards the the first and last node of a link set.

The Partnr item contains the [relation](/relation "wikilink") towards
the connected network(s).

Each value indicates a group of connected nodes. If all Partnr values
are zero, the network is fully connected.

## applies to

[data items](/data_item "wikilink") *F1* and *F2* with uint32 [value
type](/value_type "wikilink")

## conditions

The [domain units](/domain_unit "wikilink") of
[arguments](/argument "wikilink") *F1* and *F2* must match.

## since version

5.15

## example

[`unit`](/unit "wikilink")<uint32>` connected_parts := `**`connected_parts`**`(F1, F2);`

|     |     |
|-----|-----|
| F1  | F2  |
| 8   | 7   |
| 1   | 4   |
| 16  | 15  |
| 2   | 3   |
| 5   | 4   |
| 6   | 7   |
| 9   | 10  |
| 12  | 11  |
| 14  | 15  |
| 18  | 20  |
| 19  | 17  |
| 3   | 0   |
| 4   | 11  |
| 7   | 1   |
| 10  | 3   |
| 11  | 13  |
| 13  | 17  |
| 15  | 10  |
| 20  | 21  |
| 17  | 20  |

*domain linkset, nr of rows = 19*

|            |
|------------|
| **PartNr** |
| **0**      |
| **1**      |
| **0**      |
| **0**      |
| **1**      |
| **1**      |
| **1**      |
| **1**      |
| **1**      |
| **0**      |
| **0**      |
| **1**      |
| **1**      |
| **1**      |
| **0**      |
| **0**      |
| **0**      |
| **1**      |
| **1**      |
| **1**      |
| **1**      |
| **1**      |

*domain nodeSet, nr of rows = 21*