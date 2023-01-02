---
title: Case instantiation
permalink: /Case_instantiation/
---

A case or [template](/template "wikilink") instantion is defined as
using a template in an expression and setting the values for all [case
parameters](/case_parameter "wikilink").

## configuration

*Example:*

[`container`](/container "wikilink")` Cases`
`{`
`    `[`container`](/container "wikilink")` FarestDistSuper_PT := CombineDistWithANDcond(DistSupermarket/dist, DistPublicTransport/dist);`
`}`

A case instantiation is configured with an
[expression](/expression "wikilink") configured to a
[container](/container "wikilink"). In this
[expression](/expression "wikilink") the template name is used and the
values for each [case parameter](/case_parameter "wikilink") are set
between brackets.

Each [case parameter](/case_parameter "wikilink") is separated by a
comma.