*[[Grid functions]] perimeter_weighted*

## syntax

- perimeter_weighted(*rasterData*: DomainPoint -> DomainInt, *northWeight*: DomainPoint -> Float, *eastWeight*: DomainPoint -> Float, *southWeight*: DomainPoint -> Float, *westWeight*: DomainPoint -> Float)

## definition

perimeter_weighted(*rasterData*, *northWeight*, *eastWeight*, *southWeight*, *westWeight*) works as [[perimeter]], but instead of counting the edges that a cell shares with a cell of another value or with the border of the raster, it adds up the weight that the cell has for that side.

The result is an [[attribute]] with the [[values unit]] of *rasterData* as [[domain unit]] and the values unit of the weights as values unit.

## applies to

- [[data item]] *rasterData* with a two-dimensional [[domain unit]] (a [[grid domain]]) and a values unit with an integer [[value type]]
- [[attributes|attribute]] *northWeight*, *eastWeight*, *southWeight* and *westWeight* with the domain unit of *rasterData*, the same values unit and a float32 or float64 value type

## see also

- [[perimeter]]
