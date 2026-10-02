*[[Grid functions]] diversity*

## syntax

- diversity(*grid_data_item*, *radius*, *square_or_circle*)

## definition

diversity(*grid_data_item*, *radius*, *square_or_circle*) results in a new [[attribute]] with the **number of different occurrences** in the neighbourhood of each cell of the *grid_data_item*.

The [[argument]] *radius* defines the neighbourhood size, in number of cells.

The argument *square_or_circle* indicates if a square (value 0) or a circle (value 1) is used to define the shape of the neighbourhood. A square neighbourhood contains all cells with row and column offsets of at most *radius*, a circle neighbourhood contains all cells at a Euclidean distance of at most *radius* from the cell.

The neighbourhood of a cell includes the cell itself. [[null]] values and cells outside the grid are not counted. Only values within the [[range]] of the [[values unit]] of the *grid_data_item* are counted, also when that range does not start at 0 *(since 20.21.0)*.

The resulting item has the same [[domain unit]] as the *grid_data_item* and a uint8 or uint32 [[value type]] (based on the value type of the *grid_data_item*).

## applies to

- attribute *grid_data_item* with uint8 or uint32 [[value type]]
- [[parameter]] or [literal](https://en.wikipedia.org/wiki/Literal_(computer_programming)) *radius* with uint16 value type
- parameter or literal *square_or_circle* with uint16 value type

## conditions

The domain unit of the *grid_data_item* argument must be a Point value type of the group CanBeDomainUnit.

**Since GeoDMS 20.22.0** the *radius* must be a defined value of at most 32767; otherwise diversity stops with *diversity: the radius must be a defined value of at most 32767*. Before, a null radius, or one above 32767, made the operator run forever.

## example

```
attribute<uint32> divgrid (GridDomain) := diversity(sourcegrid, 2w, 1w);
```

*sourcegrid*

|      |      |      |      |      |
|-----:|-----:|-----:|-----:|-----:|
| null | 0    | 0    | 0    | 1    |
| 0    | 0    | 2    | 1    | 1    |
| 0    | 2    | 3    | 3    | 3    |
| 1    | 1    | 1    | 3    | 0    |
| 0    | 1    | 0    | 1    | 3    |

*GridDomain, nr of rows = 5, nr of cols = 5*

**divgrid**

|       |       |       |       |       |
|------:|------:|------:|------:|------:|
| **1** | **2** | **4** | **4** | **3** |
| **3** | **4** | **4** | **4** | **4** |
| **4** | **4** | **4** | **4** | **3** |
| **3** | **4** | **4** | **3** | **3** |
| **2** | **3** | **3** | **3** | **3** |

*GridDomain, nr of rows = 5, nr of cols = 5*