---
title: Template
permalink: /Template/
---

## introduction

In modelling with data, it is often useful to apply the same model logic
on different sets of parameters. The [GeoDMS](/GeoDMS "wikilink")
therefore uses templates.

*A template is defined as a set of calculation rules (model logic) with
at least one [case parameter](/case_parameter "wikilink").*

A template can be compared with a function in a programming language.

In a template [data items](/data_item "wikilink") can not be calculated,
as the value(s) for the [case parameter](/case_parameter "wikilink")(s)
are not known. To calculate the results, values need to be set for the
[case parameters](/case_parameter "wikilink").

*A case is defined as an instantiated template with values set for each
[case parameter](/case_parameter "wikilink").*

With the [GeoDMS](/GeoDMS "wikilink") results of cases can easily be
compared, as results of multiple cases can be available as different
[tree items](/tree_item "wikilink") simultaneously.

## how to configure a template

The following example shows a template used to:

-   Calculate the farest distance of two distance attributes and
-   [Instantiate another template](/Case_instantiation "wikilink") that
    aggregates the results to different spatial levels

`Template CombineDistWithANDcond`
`{`
`   `<span style="color:#008800">`// begin case parameters`</span>
`   `[`attribute`](/attribute "wikilink")<meter>` dist1 (bag/vbo);`
`   `[`attribute`](/attribute "wikilink")<meter>` dist2 (bag/vbo);`
`   `<span style="color:#008800">`// end case parameters`</span>

`   `[`attribute`](/attribute "wikilink")<meter>` farest_dist (bag/vbo) := max_elem(dist1, dist1);`

`   `[`container`](/container "wikilink")` aggregations := Aggtemplate(farest_dist);`
`}`

## name

The template CombineDistWithANDcond is the parent item of the template
and also in use as name of the template.

Don't use [function](/Operators_and_functions "wikilink") names for
templates.

## case parameters

In the example two [case parameter](/case_parameter "wikilink") are
configured: dist1 and dist2. [Case
parameters](/case_parameter "wikilink") are always configured as the
first [subitems](/subitem "wikilink") of the template.

## model logic

After the configuration of the [case
parameters](/case_parameter "wikilink"), an
[attribute](/attribute "wikilink") and a
[container](/container "wikilink") are configured. These items contain
the model logic of this template.The [case
parameters](/case_parameter "wikilink") are
[suppliers](/supplier "wikilink") of the first
[attribute](/attribute "wikilink"). This first
[attribute](/attribute "wikilink") is [supplier](/supplier "wikilink")
in the [expression](/expression "wikilink") of the second item, the
container aggregations. This container calls another template, called
Aggtemplate and uses the first [attribute](/attribute "wikilink") as
[case parameter](/case_parameter "wikilink") for this Aggtemplate to
configure a [case instantiation](/case_instantiation "wikilink").

This way a nested structure of templates calling other templates can be
set up.

## original syntax

Until [GeoDMS](/GeoDMS "wikilink") version 7.120 the syntax:

[`container`](/container "wikilink")` templateName: IsTemplate = "True" `

was used.

This syntax is still supported, but the new syntax is advised as it is
shorter.