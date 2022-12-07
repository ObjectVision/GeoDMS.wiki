---
title: Neighbourhood enrichment
permalink: /Neighbourhood_enrichment/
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

$$ \\begin{align} NE_i(x,R,K) &:= {NP_i(x, K) \\over ME_i(x,R,K)} \\\\
\\\\ ME_i(x,R,K) &:= {{SUM(x) / SUM(R)} \\over NP_i(R, K)} \\\\
\\end{align} $$

with *N**P*(*v*,*K*) defined as the
[Convolution](/Convolution "wikilink") of *v* using kernel *K*.

thus:

$NE_i(x,R,K) := {SUM(R) \\over SUM(x)} \\times {NP_i(x, K) \\over  NP_i(R, K)}$

Note that if no values are cut off at the raster boundaries, then
∑*C**o**n**v**o**l**u**t**i**o**n*(*v*,*K*) = ∑*v* × ∑*K*, from which
follows that

1.  the unit of $\\sum\\limits_i NP_i(v, K)$ is equal to the unit of the
    $\\sum\\limits_i v$ multiplied with the unit of $\\sum\\limits_i K$
2.  the unit of *N**P*<sub>*i*</sub>(*x*,*K*) is equal to the unit of x
    multiplied with the unit of SUM(K)
3.  the unit of *N**E*<sub>*i*</sub>(*x*,*R*,*K*) is 1.