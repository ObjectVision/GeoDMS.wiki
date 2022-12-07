---
title: Dijkstra options
permalink: /Dijkstra_options/
---

`This page reflects the dijkstra functions since GeoDMS version 7.212.`

*[Network functions](/Network_functions "wikilink") dijkstra options*

## options specification

The options parameter indicates how to calculate routes, which
additional [arguments](/argument "wikilink") are given and which results
are to be produced. Each section is separated by a ';', starts with a
label and indicates comma separated extra
[arguments](/argument "wikilink") between '(' and ')'. Optional results
are specified by name after a ':'. All sections, extra
[arguments](/argument "wikilink") and products must be specified in the
order of the following description. All labels and names are
case-sensitive and no intermediate spaces are allowed.

## link direction

The first section is obligatory and indicates the allowed traversal
direction of each link
([directed](https://en.wikipedia.org/wiki/Directed_graph) versus
[indirected
graphs](https://en.wikipedia.org/wiki/Graph_(discrete_mathematics)#Undirected_graph)).
It can be

-   **directed**: only routes from a startPoint to an endPoint that
    traverses each link forward from node f1 to node f2 are considered
    and not vice versa.
-   **bidirectional**: also backward traversal is considered through
    each link, from node f2 to node f1.
-   **bidirectional(link_flag)**: indicates an additional
    [argument](/argument "wikilink") Link → Bool, a boolean
    [attribute](/attribute "wikilink") of Link, that indicates for each
    link if it is to be considered as bidirectional. False indicates
    forward traversal only.

## startPoints

The optional **startPoint(Node_rel,impedance,OrgZone_rel):max_imp**
specifies a set of origin zones.

-   the **Node_rel**, optional for **dijkstra_m**, indicates the
    presence of an additional [argument](/argument "wikilink"):
    startPoint → Node, a Node [attribute](/attribute "wikilink") of
    startPoint in order to select a subset of nodes as startPoints.
    Required for the **dijkstra_s** function. Default: when omitted with
    the **dijkstra_m** function, all Nodes are considered as startPoints
    and **startPoint** := **Node**.
-   the optional **impedance** indicates the presence of an additional
    [argument](/argument "wikilink"): startPoint → Impedance, as
    departure impedance [attribute](/attribute "wikilink") of
    startPoint, useful mainly when origin zones contain multiple
    startPoints with specific departure impedances. Default value when
    omitted: zero.
-   the **OrgZone_rel**, optional for **dijkstra_m** and not allowed for
    **dijkstra_s**, indicates the presence of an additional
    [argument](/argument "wikilink"): startPoint → OrgZone, an origin
    zone [attribute](/attribute "wikilink") of startPoint, in order to
    define multiple startPoints per origin zone. Default for the
    **dijkstra_m** function when omitted: all startPoints are considered
    as separate origin zones. This option is not allowed with the
    **dijkstra_s**, where all startPoints are assumed to belong to the
    same origin zone.
-   the optional **max_imp**, indicates the production of a
    [subitem](/subitem "wikilink") OrgZone → Imp, an Imp
    [attribute](/attribute "wikilink") of OrgZone, named **MaxImp** that
    contains the maximum impedance for each OrgZone for all connected
    DstZones. This is especially useful in combination with the
    **limit(OrgZone_max_mass,DstZone_mass)** option with which one can
    produce the distance to the n-th unit of a DstZone specific
    quantity. When all Nodes are considered as separate OrgZones, one
    can specify **startPoints:max_imp**. This option is available in
    GeoDMS 7.168 and later versions.
-   when no additional [arguments](/argument "wikilink") are indicated,
    this section should be omitted; **startPoint()** is non-allowed
    syntax.
-   when no startPoints are specified (not allowed with **dijkstra_s**),
    all Nodes are considered as separate origin zones.

## endPoints

The optional **endPoint(Node_rel,impedance,DstZone_rel)** specifies a
set of destination zones.

-   the optional **Node_rel** indicates the presence of an additional
    [argument](/argument "wikilink") endPoint → Node, a Node
    [attribute](/attribute "wikilink") of endPoint in order to select a
    subset of nodes as endPoints. Default: all Nodes are considered as
    separate endPoints
-   the optional **impedance** indicates the presence of an additional
    [argument](/argument "wikilink") endPoint → MeasureType, an arrival
    impedance [attribute](/attribute "wikilink") of endPoint, useful
    mainly for when Destination Zones contain multiple endPoints.
-   the optional **DstZone_rel** indicates the presence of an additional
    [argument](/argument "wikilink") endPoint → DstZone, a destination
    zone per endPoint, in order to define multiple endPoints per
    DstZone. Default: each endPoint is considered as a separate
    destination.
-   when no additional [arguments](/argument "wikilink") are indicated,
    this section should be omitted; **endPoint()** is non-allowed
    syntax.
-   when no endPoints are specified, all Nodes are considered as
    separate destination zones.

## filters

The optional **cut(OrgZone_max_imp)** specifies that a maximum route
impedance will limit the route search, which requires as additional
[argument](/argument "wikilink"): OrgZone → Impedance, an impedance
[attribute](/attribute "wikilink") of the origin zones or a single
impedance limit parameter that is applied for all origin zones.

The optional **limit(OrgZone_max_mass,DstZone_mass)** specifies that a
maximum amount of destinations per origin zone will limit the route
development, which requires 2 additional
[arguments](/argument "wikilink"):

-   OrgZone → Mass or {∅} → Mass (must have the same [value
    type](/value_type "wikilink") as **Impedance**), a Mass
    [attribute](/attribute "wikilink") of OrgZone or a single Mass
    parameter, that sets a maximum on the amount of Mass to be reached
    at the DstZones.
-   DstZone → Mass or {∅} → Mass (must have the same [value
    type](/value_type "wikilink") as **Impedance**), a Mass
    [attribute](/attribute "wikilink") of DstZone or a single Mass
    parameter, that indicates a Mass for each DstZone, which is
    accumulated until the limit is reached for each OrgZone.

## alternative impedance

The optional **alternative(link_imp):alt_imp** specifies that an
alternative link impedance is to be used to calculate an impedance per
od-pair for further use in the interaction potential calculation.

-   This requires an additional [argument](/argument "wikilink"):
    Links → Impedance2, an alternative impedance per link, where
    Impedance2 must have the same [value type](/value_type "wikilink")
    as the original impedance, but may have a different
    [metric](/metric "wikilink").
-   the optional product **alt_imp** indicates the production of an
    Impedance2 [attribute](/attribute "wikilink") of the resulting
    od-pair entity named **alt_imp** with the total alternative
    impedance of the found routes for each od-pair.
-   when this section is omitted, the original Impedance is used in the
    interaction calculation and the unit Impedance2 is set to be equal
    to Impedance.
-   when not filtering applies, some od-pairs may represent combinations
    without connecting route. The impedance is MAX_VALUE<ImpType> there
    but the alt_imp is <null> there. Both values will not be taken into
    account in an interaction distribution.

## interaction

The optional
**interaction(OrgZone_min,DstZone_min,v_i,w_j,dist_decay,dist_logit(alpha,beta,gamma),OrgZone_alpha):D_i,M_ix,C_j,M_xj,Link_flow**
indicates the application of a free or origin constrained interaction
model following the thoughts and notation of Alonso's General Theory of
Movement (GTM) with a fixed supply elasticity per destination of 1 (thus
*β*<sub>*j*</sub> = 1.0; no constraint on the destination side).

-   the optional **OrgZone_min** indicates an additional
    [argument](/argument "wikilink"): OrgZone → Impedance2 which can
    also be a single value (an [attribute](/attribute "wikilink") of
    [void](/void "wikilink")), indicating a minimum (alternative)
    impedance to be used for each destination to
    a[void](/void "wikilink") infinite auto interaction potential for
    each origin. Default value is 0.
-   the optional **DstZone_min** indicates an additional
    [argument](/argument "wikilink"): DstZone → Impedance2 which can
    also be a single value, indicating a minimum (alternative) impedance
    to be used for each origin to a[void](/void "wikilink") infinite
    auto interaction potential for each destination. Default value is 0.
-   the obligatory **v_i** indicates an additional
    [argument](/argument "wikilink"): OrgZone → Mass which can also be a
    single value, indicating a trip generation weight per origin, aka
    *v*<sub>*i*</sub>.
-   the obligatory **w_j** indicates an additional
    [argument](/argument "wikilink"): DstZone → Mass which can also be a
    single value, indicating a trip distribution weight per destination,
    aka *w*<sub>*j*</sub>.
-   the optional **dist_decay** indicates an additional
    [argument](/argument "wikilink") *γ* : Float32 that indicates the
    rate of distance decay. The used interaction potential
    *t*<sub>*i**j*</sub> is calculated as
    *t*<sub>*i**j*</sub> := *d*<sub>*i**j*</sub><sup>−*γ*</sup>.
    -   *γ* = 1.0 thus indicates
        *t*<sub>*i**j*</sub> = 1/*d*<sub>*i**j*</sub>
    -   If no route exists from *i* to *j* (which can be visible in the
        results when no filtering was applied), *t*<sub>*i**j*</sub> is
        set to 0.
    -   *γ* = 0.0 indicates *t*<sub>*i**j*</sub> = 1, even when
        *d*<sub>*i**j*</sub> ≤ 0, except when no route exists.
    -   *γ* =  − 1.0 indicates
        *t*<sub>*i**j*</sub> = *d*<sub>*i**j*</sub>
    -   when *d*<sub>*i**j*</sub> ≤ 0 and *γ* ≠ 0.0,
        *t*<sub>*i**j*</sub> is set to zero, to
        a[void](/void "wikilink") incorporating infinite potentials when
        no minimum impedances nor departure or arrival impedances were
        specified. Auto-interaction is then excluded, but included when
        *γ* = 0.0.

<!-- -->

-   the optional **dist_logit(alpha,beta,gamma)** indicate three
    additional [arguments](/argument "wikilink") that can be used to
    alternatively define *t*<sub>*i**j*</sub> as a log-logistic distance
    decay function of *d*<sub>*i**j*</sub>:
    *t*<sub>*i**j*</sub> := (1+*e**x**p*(*α*+*β*⋅ln(*d*<sub>*i**j*</sub>)+*γ*⋅*d*<sub>*i**j*</sub>))<sup>−1</sup> = (1+*e**x**p*(*α*)⋅*d*<sub>*i**j*</sub><sup>*β*</sup>⋅*e**x**p*(*d*<sub>*i**j*</sub>)<sup>*γ*</sup>)<sup>−1</sup>.
    -   note that either **dist_decay** or
        **dist_logit(alpha,beta,gamma)** must be specified in an
        interaction section.

<!-- -->

-   the optional **OrgZone_alpha** indicates an additional
    [argument](/argument "wikilink"): OrgZone −  \> Float32 which can
    also be a single value, indicating the elasticity of origin's supply
    for the amount of demand alternatives. *α* = 1.0 indicates an
    elastic model; *α* = 0.0 indicates a push model with fixed supply
    *v*<sub>*i*</sub> per origin. Default value is 0.

Calculated products (at least one should be specified):

-   the optional **D_i**, indicates the production of a
    [subitem](/subitem "wikilink") OrgZone → Mass, a Mass
    [attribute](/attribute "wikilink") of OrgZone, named **D_i**, aka
    *D*<sub>*i*</sub>, defined as
    $D_i:= \\sum\\limits_{j} w_j \\cdot t_{ij}$.
-   the optional **M_ix**, indicates the production of a
    [subitem](/subitem "wikilink") OrgZone → Mass, a Mass
    [attribute](/attribute "wikilink") of OrgZone, named **M_ix**, aka
    *M*<sub>*i**x*</sub>, defined as
    $M_{ix} := v_i \\cdot\\ D_i^\\alpha = \\sum\\limits_{j} v_i \\cdot w_j \\cdot t_{ij} \\cdot D_i^{(\\alpha-1)}$.
    Note that when *D*<sub>*i*</sub> = 0,
    *D*<sub>*i*</sub><sup>*α*</sup> and *M*<sub>*i**x*</sub> are assumed
    to be zero, even if *α* = 0, in order to respect the fact that if
    there is no demand potential at all, it cannot be raised to a set
    demand whatever the elasticity.
-   the optional **C_j**, indicates the production of a
    [subitem](/subitem "wikilink") DstZone → Mass, a Mass
    [attribute](/attribute "wikilink") of DstZone, named **C_j**, aka
    *C*<sub>*j*</sub>, defined as
    $C_j:= \\sum\\limits_{i} v_i \\cdot t_{ij} \\cdot D_i^{(\\alpha-1)}$.
-   the optional **M_xj**, indicates the production of a
    [subitem](/subitem "wikilink") DstZone → Mass, a Mass
    [attribute](/attribute "wikilink") of DstZone, named **M_xj**, aka
    *m*<sub>*x**j*</sub>, defined as
    $M_{xj}:= w_j \\cdot C_j = \\sum\\limits_{i} v_i \\cdot w_j \\cdot t_{ij} \\cdot D_i^{(\\alpha-1)}$.
-   the optional **Link_flow**, indicates the production of a traffic
    flow network assignment, a [subitem](/subitem "wikilink")
    Link → Mass, a Mass [attribute](/attribute "wikilink") of Link,
    named **Link_flow**, aka *L**F*<sub>*l*</sub>, defined as
    $LF_l := \\sum\\limits_{l \\in i \\rightarrow j} v_i \\cdot w_j \\cdot t_{ij} \\cdot D_i^{(\\alpha-1)}$.

## traceback production

the optional **node:TraceBack** (only available for **dijkstra_s**)
produces a [subitem](/subitem "wikilink") TraceBack : Node → Link, a
Node [attribute](/attribute "wikilink") of Node, indicating for each
node which Link of the grown tree(s) traces back to the origin of
startPoint Node(s).

For the **dijkstra_m** function, producing this info is complicated by
the fact that a trace back would be available for each origin.

## od-pair specification and attribute production

the optional **od:impedance,OrgZone_rel,DstZone_rel,LinkSet**, indicates
the production of a specific kind of od-paid entity and related
[attributes](/attribute "wikilink").

-   the optional **impedance** indicates the production of a
    [subitem](/subitem "wikilink") impedance : OD → Impedance, an
    [attribute](/attribute "wikilink") with the lowest route impedance
    per found od-pair. This impedance includes startPoint(impedance) and
    endPoint(impedance) but not OrgZone_min nor DstZone_min.
-   the optional **OrgZone_rel** indicates the production of a
    [subitem](/subitem "wikilink") OrgZone_rel : OD → OrgZone, an
    [attribute](/attribute "wikilink") with the OrgZone of each od-pair.
-   the optional **DstZone_rel** indicates the production of a
    [subitem](/subitem "wikilink") DstZone_rel : OD → DstZone, an
    [attribute](/attribute "wikilink") with the DstZone of each od-pair.
-   the optional **LinkSet** indicates the production of a
    [subitem](/subitem "wikilink") LinkSet : OD → Link-sequence, an
    [attribute](/attribute "wikilink") with the sequence of Links of
    each od-pair route.

When no od-pair related products are requested (including no
**alt_imp**), the memory footprint of the operation will be greatly
reduced as intermediate potentials and route flows per od-pair are
produced per OrgZone and directly aggregated to the OrgZone, DstZone,
and/or Link level and no storage is required per od-pair simultaneously
for different OrgZones.

## production of *t*<sub>*i**j*</sub> and *M*<sub>*i**j*</sub>

In order to get *t*<sub>*i**j*</sub> and *M*<sub>*i**j*</sub>, the
calculated interaction potential and trip flow per od-pair, one can
recalculate them from the results available from
**od:impedance,OrgZone_rel,DstZone_rel**

-   When no alternative link impedance is given, define as extra
    [subitem](/subitem "wikilink") of the resulting od-pair unit:

[`attribute`](/attribute "wikilink")<float32>` t_ij := impedance >= 1e+38f ? 0.0f : distDecay == 0.0f ? 1.0f : impedance^-distDecay;`

Note that *t*<sub>*i**j*</sub> \>  = max_dist only for od-pairs without
available route, which only appears in results when no filtering option
was used. If filtering was used and it is known that distDecay is
non-zero, the above can be simplified to

[`attribute`](/attribute "wikilink")<float32>` t_ij := impedance^-distDecay;`

-   When alternative(link_imp):alt_imp is used, use:

[`attribute`](/attribute "wikilink")<float32>` t_ij := !IsDefined(alt_imp) ? 0.0f : distDecay == 0.0f ? 1.0f : alt_imp^-distDecay;`

-   When **OrgZone_min** or **DstZone_min** were specified , replace the
    last impedance measure (**impedance** or **alt_imp**) by
    -   **max_elem(impedance, min_imp\[OrgZone_rel\])** when **min_imp**
        is given per origin zone,
    -   **max_elem(impedance, min_imp\[DstZone_rel\])** when **min_imp**
        is given per destination zone, or just
    -   **max_elem(impedance, min_imp)** when it is a single value
        parameter, applied for all od-pairs.

<!-- -->

-   The *M*<sub>*i**j*</sub> can then be calculated with

[`attribute`](/attribute "wikilink")<float32>` M_ij := D_i[OrgZone_rel] <= 0.0f ? 0.0f : t_ij*D_i[OrgZone_rel]^(demand_alpha-1.0f);`

-   if the demand for each zone i is assumed to be inelastic , i.e.
    demand_alpha == 0f, this can be simplified to

[`attribute`](/attribute "wikilink")<float32>` M_ij := D_i[OrgZone_rel] <= 0.0f ? 0.0f : t_ij*(1.0f / D_i)[OrgZone_rel];`

An example of this can be found in the operator test configuration at
**/Network/UnTiled/dijkstra_all_interaction**.

## see also

-   [dijkstra general](/dijkstra_general "wikilink")
-   [dijkstra key entities](/dijkstra_key_entities "wikilink")
-   [dijkstra functions](/dijkstra_functions "wikilink")
-   [dijkstra warning](/dijkstra_warning "wikilink")
-   [dijkstra interaction
    potential](/dijkstra_interaction_potential "wikilink")
-   [dijkstra additional](/dijkstra_additional "wikilink")
-   [dijkstra future](/dijkstra_future "wikilink")
-   [dijkstra links](/dijkstra_links "wikilink")