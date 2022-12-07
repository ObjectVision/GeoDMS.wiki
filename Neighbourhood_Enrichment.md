---
title: Neighbourhood Enrichment
permalink: /Neighbourhood_Enrichment/
---

Neighbourhood Enrichment (aka NE) of *x* in *R* using kernel *K* is
defined (in the context of the
[EuClueScanner](/EuClueScanner "wikilink"), or more generic in the
context of
(dyna-)[Clue](https://www.environmentalgeography.nl/site/data-models/data/clue-model/))
as:

[Neighbourhood Potential](/Neighbourhood_Potential "wikilink") (the
[convolution](/convolution "wikilink") of a specific land use type with
a specific [kernel](/kernel "wikilink") defining a [distance
decay](/wikipedia:Distance_decay "wikilink")) divided by the
MeanEnrichment for that type and kernel (and zero if MeanEnrichment is
zero).

MeanEnrichment of a [Land Use Type](/Land_Use_Type "wikilink") and
[Kernel](/Kernel "wikilink") is defined as the sum of the occurrence of
a [Land Use Type](/Land_Use_Type "wikilink") divided by the sum of the
potential to any land use using the same [Kernel](/Kernel "wikilink"),
AKA the potential potential.

Or mathematically:

$NE_{rc}(x,R,K) := {NP_{rc}(x, K) \\over ME_{rc}(x,R,K)}$

$ME_{rc}(x,R,K) := {{SUM(x) / SUM(R)} \\over NP_{rc}(R, K)}$

with *N**P*<sub>*r**c*</sub>(*v*,*K*) defined as the
[Convolution](/Convolution "wikilink") of *v* using kernel *K*.

thus, ignoring the cases where *M**E*<sub>*r**c*</sub>(*x*,*R*,*K*) = 0
):

$NE_{rc}(x,R,K) := {SUM(R) \\over SUM(x)} \\times {NP_{rc}(x, K) \\over  NP_{rc}(R, K)}$

Note that:

1.  if no values are cut off at the raster boundaries, then
    $\\sum\\limits_{rc} NP_{rc}(v, K) = \\sum\\limits_{rc} v_{rc} \\times \\sum\\limits_{rc} K_{rc}$,
    therefore the values unit of *N**E*<sub>*r**c*</sub>(*x*,*R*,*K*) is
    defined as the values unit of ${SUM(R) \\over SUM(x)}$ multiplied
    with the values unit of ${NP_{rc}(x, K) \\over  NP_{rc}(R, K)}$,
    which is 1.
2.  assuming 0 ≤ *x*<sub>*r**c*</sub> ≤ *R*<sub>*r**c*</sub> and 0
     ≤ *K*<sub>*k**l*</sub>, it follows that
    $0 \\le {NP_{rc}(x, K) \\over  NP_{rc}(R, K)} \\le 1$ and
    $0 \\le NE_{rc}(x,R,K) \\le {SUM(R) \\over SUM(x)}$