*Allocation [[functions|Operators and functions]] discrete_alloc*

[Land-use allocation](https://github.com/ObjectVision/LandUseModelling/wiki/Allocation) is the process of the assignment of land resources for various usage purposes. It is used to find the allocation of land use to land units that maximize total suitability, given a set of claims, when endogenous interactions are disregarded. The following two allocation processes are distinguished:

1.  *continuous*: each unit of land is allocated to a percentage, indicating the expected value of each land use type for this land unit. The continuous allocation (aka probabilistic allocation) can be configured with the [[loop]] operator; see, for example, the configuration of the [Land Use Scanner demo](https://github.com/ObjectVision/LandUseModelling/wiki/Land-Use-Scanner---demo-version), and [Continuous Allocation](https://github.com/ObjectVision/LandUseModelling/wiki/Continuous-Allocation) for a description of this concept.
2.  *discrete*: each unit of land is allocated to one out of a limited set of land use types, see [[Discrete Allocation|Discrete-Allocation]] for a description of this concept. Use the discrete_alloc function, described on this page, for this allocation process.

## syntax

- [[discrete_alloc_np|Function discrete alloc np]](
  - *TypeNames*: (LUT: Uint8)->ItemName
  - *LandUnitDomain* 
  - *SuitabilityMaps*: for each *TypeNames* { *LandUnitDomain*->Int32 }
  - *MinClaims*: for each *TypeNames* { -> UInt32 }
  - *MaxClaims*: for each *TypeNames* { -> UInt32 }
  - *Threshold*: ->Int32)

- [[discrete_alloc_sp|Function discrete alloc sp]](
  - *TypeNames*: (LUT: Uint8)->ItemName
  - *LandUnitDomain* 
  - *SuitabilityMaps*: for each *TypeNames* { *LandUnitDomain*->Int32 }
  - *Regions*: UInt16 domain
  - *RegionMap*: *LandUnitDomain*->*Regions*
  - *MinClaims*: for each *TypeNames* { *Regions* -> UInt32 } 
  - *MaxClaims*: for each *TypeNames* { *Regions* -> UInt32 }
  - *Threshold*: ->Int32)

- [[discrete_alloc|Function discrete alloc]](
  - *TypeNames*: (LUT: Uint8)->ItemName
  - *LandUnitDomain*, 
  - *SuitabilityMaps*: for each *TypeNames* { *LandUnitDomain*->Int32 }, 
  - *PartioningAttribute*: LUT->P, *PartioningName*: P->itemname, 
  - *AtomicRegions*: UInt16 domain with for each *PartioningName* { *AtomicRegions*->UInt8 }, 
  - *AtomicRegionMap*: *LandUnitDomain*->*AtomicRegions*, 
  - *MinClaims*: for each *TypeNames* { Domain of *PartioningAttribute* -> UInt32 }, 
  - *MaxClaims*: for each *TypeNames* { Domain of *PartioningAttribute* -> UInt32 }, 
  - *Threshold*: ->Int32)

- discrete_alloc_np_16 - *as [[discrete_alloc_np|Function discrete alloc np]] for a uint16 land use type set*
- discrete_alloc_sp_16 - *as [[discrete_alloc_sp|Function discrete alloc sp]] for a uint16 land use type set*
- [[discrete_alloc_16|Function discrete alloc]](
  - *TypeNames*: (LUT: Uint16)->ItemName, 
  - *LandUnitDomain*, 
  - *SuitabilityMaps*: for each *TypeNames* { *LandUnitDomain*->Int32 }, 
  - *PartioningAttribute*: LUT->P, 
  - *PartioningName*: P->itemname, 
  - *AtomicRegions*: UInt16 domain with for each *PartioningName* { *AtomicRegions*->UInt8 }, 
  - *AtomicRegionMap*: *LandUnitDomain*->*AtomicRegions*, 
  - *MinClaims*: for each *TypeNames* { Domain of *PartioningAttribute* -> UInt32 }, 
  - *MaxClaims*: for each *TypeNames* { Domain of *PartioningAttribute* -> UInt32 }, 
  - *Threshold*: ->Int32)

The heuristic regimes below take the same arguments as their discrete_alloc counterparts, but rank
the land units once and then serve them in that order, without shadow prices and without
reallocation. They are faster and not optimal; see their own pages.

[[greedy_alloc]] serves the highest bidders first (ranked by best suitability):

-   [[greedy_alloc_np|greedy_alloc]]
-   [[greedy_alloc_sp|greedy_alloc]]
-   [[greedy_alloc]]

-   [[greedy_alloc_np_16|greedy_alloc]]
-   [[greedy_alloc_sp_16|greedy_alloc]]
-   [[greedy_alloc_16|greedy_alloc]]

[[needy_alloc]] serves the neediest first (ranked by regret: best minus next best suitability):

-   [[needy_alloc_np|needy_alloc]]
-   [[needy_alloc_sp|needy_alloc]]
-   [[needy_alloc]]

-   [[needy_alloc_np_16|needy_alloc]]
-   [[needy_alloc_sp_16|needy_alloc]]
-   [[needy_alloc_16|needy_alloc]]

### the _pi64 suffix: a wider perturbation term

Each of the six discrete_alloc names above also exists with an extra `_pi64` suffix:
`discrete_alloc_pi64`, `discrete_alloc_16_pi64`, `discrete_alloc_sp_pi64`,
`discrete_alloc_sp_16_pi64`, `discrete_alloc_np_pi64` and `discrete_alloc_np_16_pi64`. They take the
same arguments and produce the same result; what differs is internal.

To keep the allocation exact when several land units have equal suitabilities, the GeoDms adds an
infinitesimal perturbation `i * j` to the suitability of land unit `i` for land use type `j`
(Simulation of Simplicity). The plain names carry that term in int32, which suffices as long as
`nrLandUnits * (nrLandUseTypes - 1)` stays below 2^31. A 100 m national grid (~2.9e7 land units)
reaches that at 74 land use types; a 25 m one (~4.6e8 land units) already at 6. Past it, two land
units within one confrontation can end up with the same perturbation, and the strict ordering that
the allocation relies on no longer holds.

The GeoDms detects that and stops with an error naming the `_pi64` variant to use, so no
configuration returns a silently wrong allocation for this reason. The `_pi64` names carry the term
in int64, which puts the limit out of reach of any grid. What that costs is memory and speed: the
shadow price of each claim grows from 8 to 16 bytes, and that value is copied throughout the
reallocation queues and the price adjustment. Use the plain names unless the model is large enough
to need the wider term.

[[greedy_alloc]] and [[needy_alloc]] have no `_pi64` names: those regimes use neither shadow
prices nor the perturbation, so there is nothing for a wider term to do.

## definition

The [[discrete_alloc|Function discrete alloc]] function is used to find the discrete allocation of land use to land units that maximize total suitability under the constraints of minimum and maximum claims.

## arguments

The discrete_alloc function has 11 [[arguments|argument]]:

-   *[[TypeNames]]*: an [[attribute]] with the name of each land use type, [[value type]]: string;
-   *[[LandUnitDomain]]*: the [[domain unit]] for which the allocation is calculated, value type: uint32;
-   *[[SuitabilityMaps]]*: a [[container]] with a suitability map for each land use type, value type: int32;
-   *[[PartioningAttribute]]*: an attribute that maps each land use type to a [[partitioning|relation]] id (a set of attributes with uint8 value type);
-   *[[PartioningName]]*: an attribute that maps each partitioning to a partitioning name such as "province" or "municipality", value type: string;
-   *[[AtomicRegions]]*: the domain unit defining the set of atomic regions, value type: uint16;
-   *[[AtomicRegionMap]]*: an attribute defining to which atomic region each land unit belongs, value type: uint16;
-   *[[MinClaims]]*: a container with for each land use type an attribute that defines for each region of the partitioning that belongs to that land    use type, the minimum number of land units that should be allocated to that land use type within the region, value type: uint32;
-   *[[MaxClaims]]*: a container with for each land use type an attribute that defines for each region of the partitioning that belongs to that land use type, the maximum number of land units that should be allocated to that land use type within the region, value type: uint32. Make sure that the total
 claims are larger or equal to the number of cells in the analysis;
-   *[[Threshold]]*: a [[parameter]] defining the minimum suitability value that a land use type should have to get allocated, value type: int32;
-   *[[FeasibleSolution]]*: arbitrary container for possible future use (empty container).

## results

The function results in the following set of subitems:

-   **landuse**: the attribute containing the allocated land use types for the land units. The values unit of this attribute is a set of land use types; the domain unit is the LandUnitDomain. If the LandUnitDomain is configured as a subset of an original land use [[grid]] domain, a [[lookup]] function can be used to relate the allocated results to the original land use grid (see the example).
-   **status**: a string parameter describing whether the function resulted in an optimal solution or not. In the latter case, the reason why an optimal solution could not be reached is indicated.
-   **statusflag**: a boolean parameter with the value True if the function resulted in an optimal solution and False in all other cases.
-   **shadow_prices**: a container with [[subitems|subitem]] for each land use type. These subitems are attributes containing the shadow_prices for each land use type. The value type of these prices is int32. The domain units are the domain units of the claims for these land use types.
-   **total_allocated**: a container with subitems for each land use type. These subitems are attributes containing the number of allocated land units for each land use type. The value type of these numbers is uint32. The domain units are the domain units of the claims for these land use types.
-   **bid_price**: an attribute containing the resulting bid prices of the allocation process. The values unit of this attribute is the same as the values unit of the suitability maps; the domain unit is the LandUnitDomain.

## description

When applied iteratively and by incorporation of dynamic neighbourhood enrichment, one can simulate land use change caused by natural processes.

When applied iteratively with feedback from future (neighbourhood-dependent) yields on the current suitability, one can model a time-consistent market equilibrium.

More information on the discrete allocation function can also be found in our wiki.

## example
````
container allocate_discrete := 
   discrete_alloc(
       lu_type/name
      ,Compacted/ADomain
      ,Compacted/SuitabilityMaps
      ,lu_type/partioning
      ,lu_type/PartioningName
      ,AtomicRegions
      ,Compacted/AtomicRegionsMap
      ,claims_min
      ,claims_max
      ,threshold
      ,FeasibleSolution
   )
 {
    attribute<lu_type> alloc (GridDomain) := landuse[Compacted/BaseGrid];
 }
````
## full script

-   [[full discrete alloc script]]

## see also

- [[Spatial joins and allocation]] - *where allocation stands among the functions that match two domain units, from the join on a key to the allocation under claims*
