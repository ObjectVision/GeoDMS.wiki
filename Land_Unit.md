---
title: Land Unit
permalink: /Land_Unit/
---

A Land Unit is an atomic geographic element that is used as a smallest
geographic element in a [Land Use
Model](/Land_Use_Modelling "wikilink").

Land Units could be parcels, administrative regions or grid cells.

In a model it is assumed that [land use](/Land_Use "wikilink")
characteristics can be related to land units and thus that are
relatively homogeneous.

## discrete versus continuous allocation

-   When Land Units are small, one could reasonably assume that its use
    is homogeneous or of one type (at one specific instant of time,
    think of crop rotation) and a [discrete
    allocation](/Discrete_Allocation "wikilink") model might be useful.
-   When Land Units are larger, they are often heterogeneous (but less
    fluctuating in time) and a [continuous
    allocation](/Continuous_Allocation "wikilink") Model might be
    better.

When Land Units all have the same area (such as raster cells of an equal
area projection of the Earth's surface), and all land use types are
mutually exclusive and the intensity of land use can be assumed location
invariant (and all land use types have one claim without bandwidth for
the whole study area), a discrete allocation problem reduces to a
variant of lambda-assignment (aka [Semi Assignment
Problem](/Semi_Assignment_Problem "wikilink")).