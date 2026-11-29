*[[Grid functions]] perimeter*

## syntax

- perimeter(*rasterData*: DomainPoint -> DomainInt)

## definition

perimeter(*rasterData*) results in, for each value of the [[values unit]] of the [[grid]] [[data item]] *rasterData*, the number of edges that cells with that value share with a cell of another value or with the border of the raster.

The result is an [[attribute]] with the values unit of *rasterData* as [[domain unit]] and a uint32 count as values unit. A cell counts each of its four edges once, so a value that occurs in one cell surrounded by other values gets 4. A value that does not occur gets 0.

## applies to

- [[data item]] *rasterData* with a two-dimensional [[domain unit]] (a [[grid domain]]) and a values unit with an integer [[value type]], such as the result of [[district]]

## see also

- [[perimeter_weighted]]
- [[district]]
