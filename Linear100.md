---
title: Linear100
permalink: /Linear100/
---

Linear100 is a [ModelTraits](/ModelTraits "wikilink") for the
[EUCS](/EUCS "wikilink") model which is similar to
[Mnl100](/Mnl100 "wikilink") and [Split100](/Split100 "wikilink") with
the exception that the SuitabilityData and DynamicNeighbourData are not
transformed to 0..1 values and are combined directly, using the
weighting factor *W*<sub>*j*</sub>. All factors (suitability and
DynamicNeighbourhood) form a linear combination, which is more
compatible with the hedonic pricing concept and what has been estimated
with the linear regression, especially when the action of the shadow
prices is considered. Since shadow prices augment the transition
potentials and in the Linear100 model, the transition prices are defined
as linear combination of weighted suitability factors, both the shadow
prices and the weights could be related to a monetary unit.

Thus, the resulting Transition Potential *T**P*<sub>*i**j**t*</sub> for
allocatable land unit *i*, allocatable land use type *j* and time step
*t* is defined as

-   if not *A**l**l**o**w*<sub>*i**j**t*</sub> then
     − 5\[*E**U**R*/*m*<sup>2</sup>\]
-   if *A**l**l**o**w*<sub>*i**j**t*</sub> then
    (1−*W*<sub>*j*</sub>) \* *v*<sub>*i**j*</sub> + *W*<sub>*j*</sub> \* *N*<sub>*i**j**t*</sub>
    with *W*<sub>*j*</sub> is the j-th entry of the scenario parameter
    vector Neighbourhood/Weight.

*A**l**l**o**w*<sub>*i**j**t*</sub> is based on the allowed matrix
combined with age dependent bottom-up rules.

*v*<sub>*i**j*</sub> is defined directly as `SuitabilityData_ij` which
means that values can become much lower than -5.

`SuitabilityData_ij` is defined by `alloc1.txt` as a linear combination
of factor map data.

*N*<sub>*i**j**t*</sub> is defined directly as
`DynamicNeighbourData_ijt`.