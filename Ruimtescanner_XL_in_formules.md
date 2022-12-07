---
title: Ruimtescanner XL in formules
permalink: /Ruimtescanner_XL_in_formules/
---

Mathematical description of the [Ruimtescanner
XL](/Ruimtescanner_XL "wikilink").

# indices

-   *c* : grid-cell index, [aka](/aka "wikilink") residence index *w*.
-   *t* : time-period. The states related to the time at the start and
    end of such period are indicated by the superscript indices /(i/)
    and /(f/). *S*<sub>*t* = 0</sub><sup>*i*</sup> indicates a state *S*
    at the start of the base-year.
-   *j* : building characteristics, including building type and density,
    i.e. the number of housing units per ha, to be determined by the
    current land use (for *t* = 0) or by adaptation by a project
    developer / land owner.
-   *r* : housing zone, as defined by
    [LMS](https://www.rijkswaterstaat.nl/wegen/wegbeheer/aanleg-wegen/nederlands-regionaal-model-nrm-en-landelijk-model-systeem-lms.aspx).
-   *s* : sub region, relevant for relocation costs of households.
-   *h* : household type, including socio-economic characteristics.
    Center of activity (approximated by a classification of the present
    housing location) is represented by *s*.

# definitions

-   *Q*<sub>*h**r**s**t*</sub> : demand in \[#households\]
-   *j*<sub>*c**t*</sub> : building state (including house-densities).
-   *n*(*j*): number of housing-units related to building state j.
-   *v*<sub>*c**h**t*</sub> : valuation of building *j*<sub>*c**t*</sub>
    at *c* in \[EUR / housing-unit \] by household *h*, which are
    capitalized yields.
-   *d*<sub>*h**s**c*</sub> : relocation costs (= the transition costs
    for layer 3).
-   *v*<sub>*c**h**s**t*</sub> := *v*<sub>*c**h**t*</sub> − *d*<sub>*h**s**c*</sub>
    : valuation minus relocation costs.
-   *e*<sub>*h**t*</sub> \< 0 : price elasticity, which is assumed to be
    negative.
-   *p*<sub>*c**t*</sub> : bid-price of building *j*<sub>*c**t*</sub> in
    \[EUR / housing-unit \].
-   *P*<sub>*c**h**s**t*</sub>: Probability that a single household of
    type *h**s* occupies a housing-unit at location *c*.
-   *N*<sub>*c**h**s**t*</sub> := *P*<sub>*c**h**s**t*</sub> × *n*(*j*<sub>*c**t*</sub>):
    Expected number of households at location *c* of type *h*.
-   *w*<sub>*c**h**s**t*</sub> := exp (*v*<sub>*c**h**s**t*</sub>+*e*<sub>*h**t*</sub>×log*p*<sub>*c**t*</sub>) = *p*<sub>*c**t*</sub><sup>*e*<sub>*h**t*</sub></sup> × exp (*v*<sub>*c**h**s**t*</sub>)
-   $p_{hst} := \\left( \\sum\\limits_{c} w_{chst} \\right)^{-1}$

# initial Allocation in layer 3 at *t* = 0

To assess *P*<sub>*c**h*</sub> at *t* = 0, we use Tigris output of the
initial distribution of Households per type per LMS zone and CBS-Buurt
statistics on households per neighbourhood *b*.

A specific issue here is to [estimate a cross table from a series of
row- and
columntotals](/estimate_a_cross_table_from_a_series_of_row-_and_columntotals "wikilink").

Known:

-   *H*<sub>*b**h*</sub>: number of households of type *h* in
    neighbourhood *b*, as given by the CBS-Buurt statistics.
-   *W*<sub>*b**j*</sub>: number of residences of type *j* in
    neighbourhood *b*, as derived from the BAG.

We assume that:

-   for each neighbourhood *b*, the number of residences and households
    are (made) equal,

thus: $\\sum\\limits_{h}H_{bh} = \\sum\\limits_{j}W_{bj}$

-   *P*<sub>*c**h*</sub> is equal for all *c* in the same *b* and with
    the same *j*, thus depends only on *P*(*h*\|*b**j*).
-   *Q*<sub>*b**j**h*</sub> has a [categorical
    distribution](http://en.wikipedia.org/wiki/Categorical_distribution)
    per row *j* and zone *b* with
    *P*(*h*\|*b**j*) := *Q*<sub>*b**j**h*</sub>/*W*<sub>*b**j*</sub>
-   *Q*<sub>*b**j**h*</sub> := *f*<sub>*j*</sub> \* *f*<sub>*h*</sub> \* *P*<sub>*j**h*</sub>
    such that $\\sum\\limits_{h} Q_{bjh} = W_{bj}$ and
    $\\sum\\limits_{j} Q_{bjh} = H_{bh}$, to be determined by
    [Iterative proportional
    fitting](/Iterative_proportional_fitting "wikilink")
-   thus: $\\sum\\limits_{h} P(h\|bj) = 1$,
    $f_j = W_{bj} / \\sum\\limits_{h} f_h \* P_{jh}$, and
    $f_h = H_{bh} / \\sum\\limits_{j} f_j \* P_{jh}$.
-   *P*<sub>*j**h*</sub> is to be determined by regression of
    *H*<sub>*b**h*</sub> by *W*<sub>*b**j*</sub>, thus, written in
    matrix notation: *H* = *W* \* *P* + *ϵ* with *ϵ* a *b* × *h* matrix
    of independent stochasts with zero expectation.
-   it follows that:
    *P* := (*W*<sup>*T*</sup>\**W*)<sup>−1</sup> \* (*W*<sup>*T*</sup>\**H*)

ToDo:

-   Consider Alternative: *Q*<sub>*b**j**h*</sub> is determined by
    discrete allocation with the given constraints and suitability
    *P*<sub>*j**h*</sub>
-   Consider Alternative:
    *P* := (*W*<sup>*T*</sup>\**H*) \* (*H*<sup>*T*</sup>\**H*)<sup>−1</sup>
    which follows from regression of *W*<sub>*b**j*</sub> by
    *H*<sub>*b**h*</sub>.
-   Consider Alternative: *P* := (*W*<sup>*T*</sup>\**H*)
-   Consider Effect of possible
    [heteroscedasticity](http://en.wikipedia.org/wiki/Heteroscedasticity)
    of *ϵ* with *H*; i.e. assume *v**a**r*(*ϵ*) ∼ *H*, as each element
    of *H* is assumed to be the sum over *j* of the results of
    *W*<sub>*b**j*</sub> trials of [categorical
    distributions](http://en.wikipedia.org/wiki/Categorical_distribution)
    with conditional probabilities *P*<sub>*j*\|*h*</sub>.

# household allocation in layer 3 at *t* \> 0

Purpose of this layer is to estimate *N*<sub>*w**h*</sub><sup>*f*</sup>,
the final number of households per type per residence and the (changed)
residence prices.

For each time step *t* and zone *r*, the following is given:

-   *N*<sub>*r**h*</sub><sup>*i*</sup>, and
    *N*<sub>*r**h*</sub><sup>*f*</sup>, the initial and final number of
    households per type *h*.
-   *R*<sub>*r**h*</sub><sup>*t*, *i**n*</sup>, and
    *R*<sub>*r**h*</sub><sup>*t*, *o**u**t*</sup>, the migration from
    and to other zones during the time step.

Also, *N*<sub>*w**h*</sub><sup>*i*</sup>, an estimation of the initial
number of households per type and per residence *w* is given, which is
assumed to be or made to be a distribution of
*N*<sub>*r**h*</sub><sup>*i*</sup>.

## regional balance

The change of *N*<sub>*r**h*</sub><sup>*i*</sup> to
*N*<sub>*r**h*</sub><sup>*f*</sup> is assumed to reflect the following
processes, where *b*<sub>*r**h*</sub><sup>*t*</sup> reflect balancing
factors to keep the endogenous change equal to the given change:
$$\\begin{align}
T^t_{r f i} &:= {b^t_{rf} \\over b^t_{ri} } N^i_{ri} t_{f i} & &\\text{Transition of households} \\, i \\to f \\, \\text{with rate} \\, t_{f i} \\\\
M^t_{r f i j} &:= { b^t_{r f} \\over b^t_{r i} b^t_{r j} } { N^i_{r i} N^i_{r j} \\over N^i_{r} }m_{f i j}. & &\\text{Merge events (marriage, \\( j \\) moving in with \\( i\\) to form type \\( f \\) )} \\, i \\times j \\to f \\, \\text{with rate} \\, m_{f i j} \\\\
S^t_{r f g i} &:= {b^t_{r f} b^t_{r g} \\over b^t_{r i} } N^i_{ri} s_{f g i} & &\\text{Split events (separation, start of \\( g \\) from \\( i \\) that becomes \\( f \\) ) )} \\, i \\to f \\times g \\, \\text{with rate} \\, s_{f g i} \\\\
R^{t,out}_{rh} & & &\\text{Migration from zone \\( r \\) as determined by Tigris} \\\\
A^{t,out}_{rh} &:= { 1 \\over b^t_{rh} }  N^i_{rh} a^{out}_h & &\\text{Emigration beyond the Tigris zone scope with rate} \\, a^{out}_h \\\\
D^t_{rh} &:= { 1 \\over b^t_{rh} } N^i_{rh} d_h & &\\text{Mortality with rate} \\, d_h \\\\
O^t_{rh} &:= S^{t,g}_{rh} + R^{t,in}_{rh} + A^{t,in}_{rh}  & &\\text{Occupation events (buy, rent) by residence seekers.} \\\\
\\\\
\\text{with} \\\\
\\\\
N^i_r &:= \\sum\\limits_h N^i_{rh} & &\\text{Initial total house occupation in zone } r\\\\
S^{t,g}_{rh}  &:= \\sum\\limits_{f,i} S^t_{r f h i} & &\\text{Parting type of household-split} \\\\
R^{t,in}_{rh} & & &\\text{Migration to} \\, r \\, \\text{as projected by Tigris} \\\\
A^{t,in}_{rh} &:= b^t_{rh} N^i_h a^{t,in}_h & &\\text{Immigration from beyond Tigris Zones}
\\end{align}$$

Other events are assumed to be sequences of the above, such as Split,
Relocate and Merge.

The housing stock and its change
*Δ**N*<sub>*r*</sub><sup>*t*, *m**a**x*</sup> := *N*<sub>*r*</sub><sup>*f*, *m**a**x*</sup> − *N*<sub>*r*</sub><sup>*i*, *m**a**x*</sup>
is either occupied of vacant:
$\\sum\\limits_h {\\Delta N^t_{rh}} + \\Delta V^t_r = \\Delta N^{t,max}_{r}$.

By definition of *Δ**N*<sub>*r**h*</sub><sup>*t*</sup>, for each *r*,
*t*, and *h*, the following terms:

-   $T^{t,f}_{rh} := \\sum\\limits_i T^t_{r h i}$
-   $M^{t,f}_{rh} := \\sum\\limits_{i, j} M^t_{r h i j}$
-   $S^{t,f}_{rh} := \\sum\\limits_{g,i} S^t_{r h g i}$
-   *O*<sub>*r**h*</sub><sup>*t*</sup>

balance

-   *Δ**N*<sub>*r**h*</sub><sup>*t*</sup>
-   $T^{t,i}_{rh} := \\sum\\limits_{f} T^t_{r f h}$
-   $M^{t,i}_{rh} := \\sum\\limits_{f, j} M^t_{r f h j}$
-   $M^{t,j}_{rh} := \\sum\\limits_{f, i} M^t_{r f i h}$
-   $S^{t,i}_{rh} := \\sum\\limits_{f, g} S^t_{r f g h}$
-   *R*<sub>*h*</sub><sup>*t*, *o**u**t*</sup>.
-   *A*<sub>*r**h*</sub><sup>*t*, *o**u**t*</sup>
-   *D*<sub>*r**h*</sub><sup>*t*</sup>

Assuming market clearance (no camping at wintertime) gives that

-   *O*<sub>*r**h*</sub><sup>*t*</sup>

balances the sum of

-   $S^{t,g}_{rh} := \\sum\\limits_{f, i} S^t_{r f h i}$
-   *R*<sub>*r**h*</sub><sup>*t*, *i**n*</sup>
-   *A*<sub>*r**h*</sub><sup>*t*, *i**n*</sup>.

Substitution of *O*<sub>*r**h*</sub><sup>*t*</sup>, and reordering of
terms, gives (indices *t* and *r* are omitted for simplicity):

\\( T^f_h + M^f_h + S^f_h + S^g_h + A^{in}_h - ( T^i_h + M^i_h + M^j_h
+ S^i_h + A^{out}_h + D_h ) = \\Delta N_h + R^{out}_h - R^{in}_h \\).

Further substitution, multiplication with *b*<sub>*h*</sub>, and factor
collection gives:

*A**b*<sub>*h*</sub><sup>2</sup> + *B**b*<sub>*h*</sub> + *C* = 0

with

\\(A := N_h a^{in}_h + \\sum\\limits_i { N_i \\over b_i} \[ t_{hi} +
\\sum\\limits_f b_f ( s_{h f i} + s_{f h i} ) + \\sum\\limits_j {1
\\over b_j} { N_j \\over N_t } m_{h i j} \] \\),

*B* := *Δ**N*<sub>*h*</sub> + *R*<sub>*h*</sub><sup>*o**u**t*</sup> − *R*<sub>*h*</sub><sup>*i**n*</sup>,
and

\\( C := - N_h ( d_h + a^{out}_h + \\sum\\limits_f \[ t_{f h} +
\\sum\\limits_g b_f b_g s_{f g h} + \\sum\\limits_i { b_f \\over b_i }
{ N_i \\over N_t } ( m_{f h i} + m_{f i h} ) \] )\\),

which can be solved by [Iterative Quadratic
Fitting](/Iterative_Quadratic_Fitting "wikilink") on

$b_h = { -B \\pm \\sqrt {B^2-4AC} \\over 2A}$.

As *A* \> 0, *B* \> 0, and *C* \< 0, it follows that
$\\sqrt {B^2-4AC} > B$ and thus the only positive solution for
*b*<sub>*h*</sub> is the larger root.

## house allocation

The
*T*<sup>*i*</sup>, *M*<sup>*i*</sup>, *M*<sup>*j*</sup>, *S*<sup>*i*</sup>, *R*<sup>*o**u**t*</sup>, *A*<sup>*o**u**t*</sup>, and *D*
processes are assumed to equally affect all households in a zone of the
same type, thus (index *t* is omitted for simplicity) with
*c*<sub>*w**h*</sub> := *N*<sub>*w**h*</sub><sup>*i*</sup>/*N*<sub>*r**h*</sub><sup>*i*</sup>:
$$\\begin{align}
T^i_{wh} &:= c_{wh} T^i_{rh} \\\\
M^i_{wh} &:= c_{wh} M^i_{rh} \\\\
M^j_{wh} &:= c_{wh} M^j_{rh} \\\\
S^i_{wh} &:= c_{wh} S^i_{rh} \\\\
R^{out}_{wh} &:= c_{wh} R^{out}_{rh} \\\\
A^{out}_{wh} &:= c_{wh} A^{out}_{rh} \\\\
D_{wh}       &:= c_{wh} D_{rh}
\\end{align}$$

The resident transitions are defined accordingly:
$$\\begin{align}
T^f_{wh} &:= \\sum\\limits_i     c_{wi} T_{rfi} \\\\
M^f_{wh} &:= \\sum\\limits_{i,j} c_{wi} M_{rfij} \\\\
S^f_{wh} &:= \\sum\\limits_{i,g} c_{wi} S_{rhgi}
\\end{align}$$

To estimate the final number of households per type per residence, we
need a camping with potential buyers and renters:

*C*<sub>*r**h*</sub> := *S*<sub>*r**h*</sub><sup>*g*</sup> + *R*<sub>*r**h*</sub><sup>*i**n*</sup> + *A*<sub>*r**h*</sub><sup>*i**n*</sup>

Resulting House occupation dynamics:

\\( N^a_{wh} := N^i_{wh} + T^f_{wh} + M^f_{wh} + S^f_{wh} -
T^i_{wh} - M^i_{wh} - M^j_{wh} - S^i_{wh} - R^{out}_{wh} -
A^{out}_{wh} - D_{wh} \\) Final house occupation without reoccupation.

Note that: $N^f_{rh} = \\sum\\limits_{w \\in r} N^a_{wh} + C_{rh}$.

*N*<sub>*w**h*</sub><sup>*f*</sup> should be determined such that:

-   $\\forall r,h: \\sum\\limits_{w \\in r} N^f_{wh} = N^f_{rh}$
-   ∀*w*, *h* : *N*<sub>*w**h*</sub><sup>*f*</sup> ≥ 0
-   $\\forall w: \\sum\\limits_h N^f_{wh} \\le N^{f,max}_w$

Vacancy $V_w := N^{max}_w - \\sum\\limits_h N_{wh}$, thus
$\\Delta V_w = \\Delta N^{max}_w - \\sum\\limits_{h} \\Delta N_{wh}$.
Changes of *N*<sub>*w*</sub><sup>*m**a**x*</sup> are modeled in layer 2
as *n*(*j*<sub>*c**t*</sub>).

In each period, the housing market is cleared by allocating all
households on the camping *C*<sub>*r**h*</sub> to vacant (fractions) of
residences by a MNL choice model that incorporates the size, price, and
possibly other characteristics of the dwellings such as house-density,
accessibility, and the proximity of services, and household
characteristics, more specifically: price-elasticity.

Resulting House allocation:

$$\\begin{align}
P'_{wh} &:= N^a_{wh} / N^{max}_w \\\\
(P_{wh} - P'_{wh}) &\\sim  v_{wh} &\\text{such that} \\, \\forall r,h: \\sum\\limits_{w \\in r} P_{wh} = 1, \\text{thus}:
\\end{align}$$

-   *P*<sub>*w**h*</sub> := *p*<sub>*r**h*</sub> \* *v*<sub>*w**h*</sub>.
-   *p*<sub>*w*</sub> is such that
    $\\forall w: \\sum\\limits_{r,h} P_{wh} \* C_{rh} = \\sum\\limits_{hs} p_{rh} \* {p_w}^{e_{ht}} \* \\exp(v_{cht}-d_{cs}) \* Q_{hst} \\le n(j_{ct}) \\space \\bot \\space p_w \\ge 0$.

Note that:

-   *C*<sub>*r**h*</sub> indicates the demand on time *t* for specific
    *r**h*. The increase/decrease of total demand
    $\\overset{.}C_{r} := \\Delta \\sum\\limits_{h}C_{rh} / \\Delta t$
    is communicated to project developers in layer 2. The specific
    demands are communicated by higher or by higher or lower
    *P*<sub>*c**h**s**t*</sub>.
-   if *e*<sub>*h**t*</sub> equals a constant *e*<sub>*t*</sub>
    independent from household type *h*, then
    *p*<sub>*c**t*</sub><sup>*e*<sub>*t*</sub></sup> and
    *p*<sub>*h**t*</sub> can be solved simultaneously by [Iterative
    proportional fitting](/Iterative_proportional_fitting "wikilink")
    with exp (*v*<sub>*c**h**s**t*</sub>) as proxy on the following two
    equations that follow from the definitions:

${p_{ct}}^{e_t} = {n(j_{ct}) \\over \\sum\\limits_{hs} p_{hst} \* Q_{hst} \* \\exp(v_{chst})}$
and
$p_{hst} = {1 \\over \\sum\\limits_{c} {p_{ct}}^{e_t} \* \\exp(v_{chst})}$

Assumptions:

-   *v*<sub>*c**h**s**t*</sub> is a linear combination of household type
    dependent characteristics and location specific characteristics and
    household center of activity *s*, but not the price.

# layer 2

-   *v*<sub>*c**j**h**s**t*</sub> : valuation of potential building *j*
    at location *c* in \[EUR / housing-unit \] by household *h**s*,
    which are capitalized yields minus relocation costs (= the
    transition costs for layer 3).
-   *p*<sub>*c**j**t*</sub> : price of building j at location c and time
    t in \[EUR / housing-unit \].
-   *P*<sub>*c**j**h**s**t*</sub>: Probability that a single household
    of type *h**s* occupies a housing-unit of type j at location *c*.
-   *w*<sub>*c**j**h**s**t*</sub> := *e**x**p*(*v*<sub>*c**j**h**s**t*</sub>−*e*<sub>*h**t*</sub>\*log*p*<sub>*c**t*</sub>)

Determination of \* *p*<sub>*c**j**t*</sub> of each alternative *j* in
layer 2 is similar to the actual price determination for current *j* in
layer 3; *p*<sub>*h**s**t*</sub> are assumed fixed.

-   *s*<sub>*c**j**t*</sub> := *n*(*j*) \* *p*<sub>*c**j**t*</sub> − *T*(*j*<sub>*c**t*</sub>→*j*)
    : suitability of development *j*.

Simulation of the building development process *j*<sub>*c*</sub> is
based on yield maximization $\\sum\\limits_{c} s_{cjt}$, under
restriction of:

-   building volume
    $\\sum\\limits_{c} T(j_{ct} \\rightarrow j_c) \\le B_t \* \\Delta t \\space \\bot \\space \\lambda_t \\ge 0$
-   per region at least built number of housing-units:
    $\\overset{.}Q_{rt} + Q_{rt} - \\sum\\limits_{c}n(j_{ct}) \\le (n(j_c)-n(j_{ct})) \\space \\ \\bot \\space \\lambda_{rt} \\ge 0$

Thus:

-   $\\sum\\limits_{c} n(j_c) \* p_{cjt} + \\lambda_{rt} \* (n(j_c)-n(j_{ct}))- (1+\\lambda_t)\*T(j_{ct} \\rightarrow j_c) \\ge 0 \\space \\bot \\space \\sum\\limits_{c} T(j_{ct} \\rightarrow j_c) \\le B_t \* \\Delta t$

Large timesteps, represented by large *B*<sub>*t*</sub> result in
oscillation of building volume and prices; smaller *B*<sub>*t*</sub>
result in development yield adjustment based on adjusted demand prices.

# possible closed form

-   $n(j) \\uparrow \\space \\Rightarrow \\space v_j\*n(j) \\uparrow$
-   $n(j) \\uparrow \\space \\Rightarrow \\space v_j \\downarrow$

. bijvoorbeeld s:= j\*S_w met S_w daalt lineair bij stijgende dichtheid.
t_cjt(j_ct) : j^ -> t^ en j^ -> (dt/dj)^ bijvoorbeeld: t = (j-j_ct) \*
T_w en T_w stijgt met j.

v_cjt := s_cjt-t_cjt

j = combinatie van land use type, dichtheid, kwaliteit en verder alles
wat mogelijk relevant is.

max j(c): v_cjt subject to #woningen wordt gehaald.

# \> v_cjt + lambda_Q\*j \>

v_cj't + lambda_Q\*j' EN ( lambda_Q \>= 0 ORTHO SUM(j) \>= Q_rt )

# \> d(v +lambda_Q) / dj

0

Als v = aj^2 + bj + c met a \< 0 Dan d(v +lambda_Q) / dj =
2aj+b+lambda_W Dus j = (b+lambda_W) / -2a

# links / bronnen

-   notitie uit mail van 2013-06-25
-   [Ruimtescanner L in
    formules](/Ruimtescanner_L_in_formules "wikilink")

# TODO lijst

Maarten

1.  Hierboven documenteren van het samenvoegen in 1 loop van laag 2
    (gebouwen) en laag 3 (gebruik van verblijfsobjecten).
2.  testen en calibreren rsl_alloc over meerdere perioden (sloop en
    nieuwbouw integreren in de bestaande voorraad).
3.  implementeren
    <http://www.pbl.nl/sites/default/files/cms/publicaties/Dynamiek_stedelijke_milieus_web_PBL.pdf>
    als constructie opties.

Bart

1.  rekenregels voor geschiktheden bepalen per combinatie van gebouwtype
    en actortype.
    -   basisjaar situatie obv NVM, etc.
    -   zichtjaren obv Tigrix woz-indices
2.  opschonen van de RSXL config.
3.  check zonale mismatches BAG-LMS, zie:
    /Zichtjaren/Run1/Scenarios/test2013/RunPeriods/Y2010_Y2020/rsl_alloc/SimYears/Y2011/Ratio_LMS_vow @r3592.

Validatie

1.  ter vergelijking met de endogene balancing prices:
    -   biedprijzen per m2 of woning per actortype (huishoudenstype en
        TGL7).
    -   verzamelen prijzen per m2 bvo per gebouwtype per regio (tbv
        toegevoegde waarde van transities)
2.  RO restricties bijwerken.
3.  checken geimplementeerde bouw- en sloopkosten.

Onderscheid huur/koop

1.  uitwerken of en hoe in RSXL op te nemen. Welke data en
    classificaties moeten worden uitgesplitst en waar heeft dit
    onderscheid invloed op de allocatie.

Indicatoren

-   balansprijs per zone, actortype en per gebouwtype
-   conversiepaden, van betaande omgevingen naar constructieopties; flow
    VBO's per gebouwtype en per actortype.
-   totale sloop- en bouwkosten per region, type, etc.
-   restende schaarste, niet feasible allocaties of onbetaalbare
    transities (bij controntatie met exogene biedprijzen).
-   soil sealing