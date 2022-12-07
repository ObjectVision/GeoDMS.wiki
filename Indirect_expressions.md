---
title: Indirect expressions
permalink: /Indirect_expressions/
---

## introduction

In modelling the same modelling logic is often applied to different
(sets of) parameters. A model might for instance be calculated for
multiple years, regions etc.

In these cases you would like to configure the model logic once. For
this purpose, the [GeoDMS](/GeoDMS "wikilink") uses the concept of meta
modelling, with indirect [expressions](/expression "wikilink").

An indirect [expression](/expression "wikilink") is defined as an
[expression](/expression "wikilink") in which one or more elements are
based on the contents of other items in the configuration. The resulting
direct [expressions](/expression "wikilink") are generated using the
indirect [expression](/expression "wikilink") logic and the items used
in the configuration.

## syntax

[`attribute`](/attribute "wikilink")<bool>` total (rdc_100l) := ='or('+asItemList(ggEndogenous/Name)+')';`

or in the original syntax:

[`attribute`](/attribute "wikilink")<bool>` total (rdc_100l) :  expr = "='or('+asItemList(ggEndogenous/Name)+')'";`

An indirect [expression](/expression "wikilink") always starts with an
equals sign (**=**) character. In these expressions two elements are
distinguished:

1.  fixed, non generated elements, configured between single quotes. In
    the example the or function will be part of the evaluated
    expression.
2.  generated elements, that need to result in a string. In the example
    the function asItemList will be evaluated and the results of this
    evaluation will be part of the evaluated expression.

## two step processing

An indirect [expression](/expression "wikilink") is processed in two
steps:

1.  First the indirect [expression](/expression "wikilink") is evaluated
    to a direct expression. In the example this evaluation results in
    the [expression](/expression "wikilink"): "or(woon_bc, woon_cd,...,
    agr_kweekerij)". Evaluated [expressions](/expression "wikilink") are
    visible in the GeoDMSGUI, Detail Page > General > CalculationRule.
2.  The direct [expression](/expression "wikilink") is calculated.

Indirect expressions are a powerful feature for the configuration of
generic modelling logic. But be cautious with the indirect expressions,
as they tend to make configurations more difficult to understand.

## use in conditions

Indirect expressions can be used to configure a condition (iif function)
with the following advantages:

1.  In the evaluation of an [iif](/iif "wikilink") function, both the
    then and else [subexpressions](/Subexpressions "wikilink") are
    calculated. If an indirect expression is used, the resulting
    [expression](/expression "wikilink") will only contain the then or
    else [subexpression](/Subexpressions "wikilink"), the other
    statement does not have to be calculated.
2.  Some functions like [GeoDMSVersion](/GeoDMSVersion "wikilink") are
    session-specific. This means all results of
    [expressions](/expression "wikilink") directly or indirectly using
    the results of an [expression](/expression "wikilink") in which
    these functions is used, will not be stored persistently and need to
    be recalculated each time the application is rerun. If a function
    like [GeoDMSVersion](/GeoDMSVersion "wikilink") is configured as
    condition in the indirect expression, the resulting generated
    [expression](/expression "wikilink") will not contain the
    [GeoDMSVersion](/GeoDMSVersion "wikilink") function anymore. The
    item result itself and all the derived items can still be
    persistently stored in the [CalcCache](/CalcCache "wikilink").