---
title: Expression
permalink: /Expression/
---

## introduction

The [GeoDMS](/GeoDMS "wikilink") is intended to configure calculations,
indicators, model components and chains. It offers a powerful set of
[operators & functions](/Operators_and_functions "wikilink") to
configure and calculate the calculation/model logic in an efficient and
transparent way. Quality control in the model logic is implemented by
the management of dependencies and checking the consistency of
calculations.

Although it is possible to execute external components with the GeoDMS,
it is advised to configure especially the core components of a model in
GeoDMS [operators & functions](/Operators_and_functions "wikilink") , to
be able to use the full functionality of the GeoDMS modeling
environment. External components keep their 'black box' character, which
limit the transparency, efficiency and control of a the model
configuration in the GeoDMS.

## characteristics

<div style="column-count:2;-moz-column-count:2;-webkit-column-count:2">

-   [Management of dependencies](/Management_of_dependencies "wikilink")
-   [Constant state of data
    items](/Constant_state_of_data_items "wikilink")
-   [Explicit configuration of value
    types](/Explicit_configuration_of_value_types "wikilink")
-   [Subexpressions](/Subexpressions "wikilink")
-   [Unit_metric consistency](/Unit_metric_consistency "wikilink")
-   [CalcCache mechanim to cache (interim)
    results](/CalcCache_mechanim_to_cache_(interim)_results "wikilink")

</div>

## how to configure

<div style="column-count:2;-moz-column-count:2;-webkit-column-count:2">

-   [Expression syntax](/Expression_syntax "wikilink")
-   [Indirect expressions](/Indirect_expressions "wikilink")
-   [External components](/External_components "wikilink")

</div>

## fast calculations

The [GeoDMS](/GeoDMS "wikilink") is used interactively, even with large
data sets. This can only be achieved if calculations are performed fast,
limiting the waiting time of the user for results.

Much attention in the development of the [GeoDMS](/GeoDMS "wikilink") is
being paid to efficient calculation processes. This is integral
characteristic of the [GeoDMS](/GeoDMS "wikilink"), taking into account
the following aspects

<div style="column-count:2;-moz-column-count:2;-webkit-column-count:2">

-   [data model](/data_model "wikilink")
-   [calculation management](/calculation_management "wikilink")
-   [algorithmic techniques](/algorithmic_techniques "wikilink")
-   [programming architecture](/programming_architecture "wikilink")
-   [system architecture](/system_architecture "wikilink")