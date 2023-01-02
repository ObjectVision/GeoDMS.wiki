---
title: Continuous Allocation
permalink: /Continuous_Allocation/
---

# specification

Continuous [Allocation](/Allocation "wikilink") in the context of the
GeoDMS is solving the following equation given the
[Suitabilities](/Suitability "wikilink") *S*<sub>*i**j*</sub> for each
[Land Use Type](/Land_Use_Type "wikilink") *j* and [Land
Unit](/Land_Unit "wikilink") *i*:

*X*<sub>*i**j*</sub> := *a*<sub>*i*</sub>*b*<sub>*j*</sub>*e*<sup>*β**S*<sub>*i**j*</sub></sup>

subject to

-   for each claim j:
    $ClaimMin_j \\le \\sum\\limits_{i}{X_{ij}} \\le ClaimMax_j$
    -   with *b*<sub>*j*</sub> \< 1 only if ClaimMax is binding
    -   and *b*<sub>*j*</sub> \> 1 only if ClaimMin is binding

<!-- -->

-   and for each land unit i: $\\sum\\limits_{j}{X_{ij}} = L_{i}$

Compare this with [Discrete
Allocation](/Discrete_Allocation "wikilink").

When *L*<sub>*i*</sub> = 1 for each [Land Unit](/Land_Unit "wikilink")
i, we call this a [Probabilistic
Allocation](/Probabilistic_Allocation "wikilink") problem. When
*C**l**a**i**m**M**i**n*<sub>*j*</sub> = *C**l**a**i**m**M**a**x*<sub>*j*</sub>,
we call this an [iterative proportional
fitting](/iterative_proportional_fitting "wikilink") problem.

# corollaries

note that

-   from substituting *x*<sub>*i**j*</sub> in the land unit restriction
    it follows that
    $a_i = L_i / \\sum\\limits_{j}{b_j e^{\\beta S_{ij}}}$
-   and similarly,
    -   if *C**l**a**i**m**M**a**x*<sub>*j*</sub> is binding then
        $b_j \~=\~ ClaimMax_{j} / \\sum\\limits_{i}{a_i e^{\\beta S_{ij}}}$
    -   if *C**l**a**i**m**M**i**n*<sub>*j*</sub> is binding then
        $b_j \~=\~ ClaimMin_{j} / \\sum\\limits_{i}{a_i e^{\\beta S_{ij}}}$

<!-- -->

-   ln *X*<sub>*i**j*</sub> = ln *a*<sub>*i*</sub> + ln *b*<sub>*j*</sub> + *β**S*<sub>*i**j*</sub>
-   *β**S*<sub>*i**j*</sub> = ln *X*<sub>*i**j*</sub> − ln *a*<sub>*i*</sub> − ln *b*<sub>*j*</sub>

# shadow price interpretation

 − *β*<sup>−1</sup>ln *a*<sub>*i*</sub> can be interpreted as the shadow
price of land unit i, thus very suitable land units have a high price.

 − *β*<sup>−1</sup>ln *b*<sub>*j*</sub> can be interpreted as the shadow
price of Claim j: taxation or subsidy of the claimed land may be
required to get the allocation not to exceed the maximum claim, nor
remain below the minimum claim respectively.

# entropy maximization

The solution *X*<sub>*i**j*</sub> maximizes the following entropic
quantity:

$E := \\sum\\limits_{ij}{X_{ij} (1 + \\beta S_{ij})} - X_{ij} \\ln X_{ij}$
subject to the same restrictions.

This is shown by the fact that
∂*E*/∂*X*<sub>*i**j*</sub> = *β**S*<sub>*i**j*</sub> − ln *X*<sub>*i**j*</sub>
and the KKT condition
∂*E*/∂*X*<sub>*i**j*</sub> + ln *a*<sub>*i*</sub> + ln *b*<sub>*j*</sub> = 0

implies that

*β**S*<sub>*i**j*</sub> = ln *X*<sub>*i**j*</sub> − ln *a*<sub>*i*</sub> − *l**n**b*<sub>*j*</sub>

# usage

Continuous Allocation (aka probabilistic allocation) is used to find the
allocation of land use to land units that fits best to the suitability
maps when endogenous interactions are disregarded, but some form of beta
dependent entropy is allowed.

Given suitabilities *S*<sub>*i**j*</sub> for land unit *i* and land use
type *j*, the share of land of unit *i* allocated to type *j* is usually
defined by the logit transformation
${\\exp(\\beta S_{ij})}\\over{\\sum\\limits{k}\\exp(\\beta S_{ik})}$.

This solution can be considered as the expected amount of land use for
each type when the actual suitabilities are assumed to have a Weibull
distributed error term and the land users with the highest suitability
always get to use the land unit.

In the GeoDms, continuous allocation can be implemented by using the
loop or for_each operator. Earlier version of the Land Use Scanner,
applied only continuous allocation. Later versions also included
[Discrete Allocation](/Discrete_Allocation "wikilink").

# link(s)

-   The [Land Use Scanner: An integrated GIS based model for long term
    projections of land use in urban and rural areas, M. Hilferink, P.
    Rietveld](http://www.objectvision.nl/media/GeoDMS/doc/Land%20Use%20Scanner.pdf)