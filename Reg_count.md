---
title: Reg count
permalink: /Reg_count/
---

*[Aggregation functions](/Aggregation_functions "wikilink") reg_count*

## syntax

-   reg_count(*a*, *b*, *c*, *d*)

## definition

reg_count(*a*, *b*, *c*, *d*) results in a set of
[attributes](/attribute "wikilink") with the **count** of the non
[null](/null "wikilink") values of [attribute](/attribute "wikilink")
*a*, for each value class in a named by
[attribute](/attribute "wikilink") *b* per region towards the regional
level defined in the string [attribute](/attribute "wikilink") *d*.

The labels in this string [attribute](/attribute "wikilink") *d* need to
refer to the names of the [relations](/relation "wikilink") in
[container](/container "wikilink") *c*.

The [values unit](/values_unit "wikilink") for each resulting [data
item](/data_item "wikilink") is uint32 and the [domain
units](/domain_unit "wikilink") depend on the values unit of the
corresponding relations.

The *reg_count_uint16*/*reg_count_uint8* versions can be used in the
same manner as the reg_count function, resulting in [data
items](/data_item "wikilink") with a [uint16](/uint16 "wikilink") or
[uint8](/uint8 "wikilink") [values unit](/values_unit "wikilink").

## applies to

-   [attribute](/attribute "wikilink") *a* with uint32 [value
    type](/value_type "wikilink")
-   [attribute](/attribute "wikilink") *b* with string [value
    type](/value_type "wikilink")
-   [container](/container "wikilink") *c*
-   [attribute](/attribute "wikilink") *d* with string [value
    type](/value_type "wikilink")

## conditions

1.  The [domain unit](/domain_unit "wikilink") of
    [attribute](/attribute "wikilink") *a* must match with the
    [domain](/domain_unit "wikilink") of the
    [attributes](/attribute "wikilink") in
    [container](/container "wikilink") *c*.
2.  The [values unit](/values_unit "wikilink") of
    [attribute](/attribute "wikilink") *a* has to be the
    [domain](/domain_unit "wikilink") of
    [attributes](/attribute "wikilink") *b* and *d*.
3.  The values of [attribute](/attribute "wikilink") *d* need to refer
    to [subitem](/subitem "wikilink")
    [attributes](/attribute "wikilink") in
    [container](/container "wikilink") *c*.
4.  The [value type](/value_type "wikilink") of the
    [attributes](/attribute "wikilink") in
    [container](/container "wikilink") *c* must be of the group
    CanBeDomainUnit.

## since version

5.85

## example

[`container`](/container "wikilink")` reg_count`
`{ `
`   `[`container`](/container "wikilink")` units`
`   {`
`      `[`unit`](/unit "wikilink")<uint32>` Domain: `[`nrofrows`](/NrofRows "wikilink")` = 10;`
`      `[`unit`](/unit "wikilink")<uint8>`  RegioA: `[`nrofrows`](/NrofRows "wikilink")` = 5;`
`      `[`unit`](/unit "wikilink")<uint8>`  RegioB: `[`nrofrows`](/NrofRows "wikilink")` = 3;`
`      `[`unit`](/unit "wikilink")<uint8>`  Class:  `[`nrofrows`](/NrofRows "wikilink")` = 4`
`      {`
`         `[`attribute`](/attribute "wikilink")<string>` label: ['Class1','Class2','Class3','Class4'];`
`      }`
`   }`
`   `[`container`](/container "wikilink")` regios`
`   {`
`      `[`attribute`](/attribute "wikilink")<units/RegioA>` A (units/Domain): [0,0,1,2,3,0,4,2,1,0];`
`      `[`attribute`](/attribute "wikilink")<units/RegioB>` B (units/Domain): [1,0,2,2,0,0,1,2,1,0];   `
`   }`
`   `[`attribute`](/attribute "wikilink")<units/Class>` src  (units/Domain): [0,1,3,2,0,1,2,1,0,3];`
`   `[`attribute`](/attribute "wikilink")<string>`      refs (units/Class):  ['A','A','B','A'];`
`   `
`   `[`container`](/container "wikilink")` attributes := `
`      `**`reg_count`**`(`
`           src`
`         , units/Class/label`
`         , Regios`
`         , refs`
`     );`
`}`

|                       |                       |                       |
|-----------------------|-----------------------|-----------------------|
| **attributes/class1** | **attributes/class2** | **attributes/class4** |
| **1**                 | **2**                 | **1**                 |
| **1**                 | **0**                 | **1**                 |
| **0**                 | **1**                 | **0**                 |
| **1**                 | **0**                 | **0**                 |
| **0**                 | **0**                 | **0**                 |

*domain RegioA, nr of rows = 5*

|                       |
|-----------------------|
| **attributes/class3** |
| **0**                 |
| **1**                 |
| **1**                 |

*domain RegioB, nr of rows = 3*