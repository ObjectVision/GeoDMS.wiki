---
title: Semi Assignment Problem
permalink: /Semi_Assignment_Problem/
---

The Semi Assignment Problem (SAP) [aka](/aka "wikilink")
lambda-assignment [aka](/aka "wikilink") simple b-matching is the
algorithmic problem of finding the *X*<sub>*i**j*</sub> \>  = 0 for each
land unit *i* and land use type *j* that solves the following
[optimization problem](/wikipedia:Optimization_problem "wikilink") for
given suitabilities *S*<sub>*i**j*</sub>:

$\\max \\sum\\limits_{ij}{X_{ij} \* S_{ij}}$ subject to

for each *j*: $\\sum\\limits_{i}{X_{ij}} \<= b_j$ and for each land
unit *i*: $\\sum\\limits_{j}{X_{ij}} = 1$

Thus *X*<sub>*i**j*</sub> represents whether land unit *i* is allocated
to land use type *j* and only one single allocation per land unit is
allowed.

This differs in two aspects from the [Discrete
Allocation](/Discrete_Allocation "wikilink"):

1.  *b*<sub>*j*</sub> only enables strict equality claims, thus no slack
    is allowed between min and max claims in this problem formulation
2.  claims are not related to regions (sub sets of the set of [land
    units](/land_units "wikilink")) although formally this restriction
    can be circumvented by defining a separate land use types for each
    region and assigning prohibitive negative values to the suitability
    of those types in other regions.

SAP is a generalization of
[LAP](http://en.wikipedia.org/wiki/Assignment_problem)

SAP is a specialization of the [Transportation
Problem](http://en.wikipedia.org/wiki/Transportation_problem)