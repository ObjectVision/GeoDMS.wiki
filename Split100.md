---
title: Split100
permalink: /Split100/
---

The transition potential calculation variant Split100 differs from
[Mnl100](/Mnl100 "wikilink") by the replacement of the Multi Nomimal
Logit transformation of *S*<sub>*i*</sub>*j* and *N*<sub>*i*</sub>*j**t*
respectively by a binomial logit transformation .

*S**u**i**t**a**b**i**l**i**t**y**L**o**g**i**t*<sub>*i**j*</sub> is
defined by `Rules/SuitabilityLogitExpr` as the logit of
*v*<sub>*i**j*</sub>.

And furthermore

<m>DynamicNeighbour_ijt</m> here is defined by
`Rules/DynamicNeighbourLogitExpr` as the logit of
*N*<sub>*i**j**t*</sub>, the linear combination of neighbourhood data.

For the rest, all definitions are equal to those for
[Mnl100](/Mnl100 "wikilink").

Split100 most closely resembles the calculation of transition potentials
in DynaClue, especially when [Neighbourhood
Enrichment](/Neighbourhood_Enrichment "wikilink") would be reactivated.
The definitions of [Mnl100](/Mnl100 "wikilink") and
[Linear100](/Linear100 "wikilink") more closely reproduce what has been
estimated by the logistic regressions on suitability factors and
neighbourhood enrichment or potential.

Thus, The resulting Transition Potential *T**P*<sub>*i**j**t*</sub> for
allocatable land unit *i*, allocatable land use type *j* and time step
*t* is defined as

-   if not *A**l**l**o**w*<sub>*i**j**t*</sub> then
     − 5\[*E**U**R*/*m*<sup>2</sup>\]
-   if *A**l**l**o**w*<sub>*i**j**t*</sub> then
    (1−*W*<sub>*j*</sub>) \* *S*<sub>*i**j*</sub><sup>*L*</sup> + *W*<sub>*j*</sub> \* *N*<sub>*i**j**t*</sub><sup>*L*</sup>
    with *W*<sub>*j*</sub> is the j-th entry of the scenario parameter
    vector Neighbourhood/Weight.

*S*<sub>*i**j*</sub><sup>*L*</sup> is defined by
`Rules/SuitabilityLogitExpr` as
$exp(v_{ij}) \\over {1 + \\exp(v_{ij})}$

*v*<sub>*i**j*</sub> is defined by `Rules/SuitabilityExpExpr` as
`min_elem(MakeDefined(SuitabilityData_ij, -1000000.0), 80.0)` which
means that undefined SuitabilityData is replaced by a very negative
value and very positive values are capped to a maximum of 80 to prevent
numeric overflows in the [exponential
function](http://en.wikipedia.org/wiki/Exponential_function).

`SuitabilityData_ij` is defined by `alloc1.txt` as a linear combination
of factor map data.

*N*<sub>*i**j**t*</sub><sup>*L*</sup> is the combined neighbourhood
value, which is defined by `Rules/DynamicNeighbourLogitExpr` as
$\\exp(N_{ijt}) \\over {1+\\exp(N_{ikt})}$

*N*<sub>*i**j**t*</sub> is defined by `Rules/DynamicNeighbourExpExpr` as
`min_elem(Alloc2/ConstWeight_j + DynamicNeighbourData_ijt, 80.0)` which
means that very positive values are capped to a maximum of 80 to prevent
numeric overflows in the exponent function.