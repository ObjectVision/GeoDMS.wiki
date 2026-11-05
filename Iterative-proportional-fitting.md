Iterative Proportional Fitting (IPF) are disaggregation methods to obtain doubly constrained matrix cell values *X*<sub>*ij*</sub> proportional to a
given strictly positive interaction measure ([[aka]] proxy) *C*<sub>*ij*</sub> given restrictions on row and column totals *T*<sub>*i*.</sub> and *T*<sub>.*j*</sub>.

We introduce *a*<sub>*i*</sub> and *b*<sub>*j*</sub> to express *X*<sub>*ij*</sub> as *a*<sub>*i*</sub>*b*<sub>*j*</sub>*C*<sub>*ij*</sub>.

It follows that:

$$a_i := \frac{T_{i}}{\sum\limits_{j}{b_j C_{ij}}}$$ 

and

$$b_j := \frac{T_{j}}{\sum\limits_{i}{a_i C_{ij}}}$$

An IPF is used to solve the [Continuous Allocation](https://github.com/ObjectVision/LandUseModelling/wiki/Continuous-Allocation) of the earlier versions of the Land Use Scanner by using *e*<sup>*β**s*<sub>*i**j*</sub></sup>
as proxy.

# applications of IPF

- Doubly Constrained Gravity Models of Spatial Interaction 
- [Trip Distribution](http://en.wikipedia.org/wiki/Trip_distribution) in Transport modelling is often modelled as doubly constrained gravity model
- [Continuous Allocation](https://github.com/ObjectVision/LandUseModelling/wiki/Continuous-Allocation) where land units are sources and claims for land use are destinations.

# more Links

- [[Estimate a cross table from a series of row and columntotals|Estimate-a-cross-table-from-a-series-of-row--and-columntotals]]: a GeoDMS configuration example of an IPF
- https://en.wikipedia.org/wiki/Iterative_proportional_fitting
- [IPF RIVM/PBL paper](https://www.rivm.nl/publicaties/iteratief-proportioneel-fitten-methodiek-en-toepassing-voor-woonruimteverdeling-in) (in Dutch)
and [here](https://www.rivm.nl/bibliotheek/rapporten/711931004.pdf)
- [LAND USE SCANNER: An integrated GIS based model for long term projections of land use in urban and rural areas, Maarten Hilferink and Piet    Rietveld](http://www.springerlink.com/content/25ejd7vyu6vbbcej/) Article on SpringerLink describing the Continuous Allocation in the Land Use Scanner
- [video on the number type of exact solutions](https://www.youtube.com/watch?v=-uIwboK4nwE) and related [paper of Eric Rowland and Jason Wu](https://arxiv.org/abs/2409.02789)
- [[Spatial joins and allocation]], step 4, for where this fitting sits among the other join and allocation functions