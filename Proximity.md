*[[Grid functions]] proximity*

## syntax

- proximity(*grid_data_item*, *kernel*)

## definition

For each cell in the *grid_data_item*, the values of the cell and its neighbourhood cells are multiplied with the corresponding values in the kernel taking that cell as the focal point in the kernel. The resulting cell value is the **maximum** of these multiplications. The maximum is never below 0: a cell whose multiplications are all negative gets 0.

The resulting [[value type]] is float32 or float64, based on the value type of the *grid_data_item*. The resulting [[domain unit]] is the domain unit of the *grid_data_item* [[attribute]].

A [Fast Fourier Transformation](https://nl.wikipedia.org/wiki/Fast_Fourier_transform), which makes [[potential]] fast for large kernels, calculates sums and not maxima. The proximity function therefore multiplies every cell with every kernel value directly, and its calculation time grows with the size of the kernel.

In other GIS software this operation is also known as the [focal statistics](http://webhelp.esri.com/arcgisdesktop/9.3/index.cfm?TopicName=Focal%20Statistics), statistic type: MAXIMUM

## description

See [[potential with kernel]] for more information on how to configure different kernels.

## applies to

- attribute *grid_data_item* with float32 or float64 [[value type]]

## conditions

The domain unit of *grid_data_item* must be a Point value type of the group CanBeDomainUnit.

A [[null]] in the kernel counts as 0, as a null in the *grid_data_item* does.

## performance

O(n\*k) operations for a grid of n cells and a kernel of k cells, as every cell is multiplied with every kernel value. A large kernel therefore makes proximity slow. The tiles of the *grid_data_item* are calculated in parallel. Memory usage is proportional to the grid size.

## example
```
attribute<float32> proxgrid (GridDomain) := proximity(float32(sourcegrid), pot3Range/RelWeight);
```

*sourcegrid*

|            |  |  |  |  |
|-----------:|-:|-:|-:|-:|
| null       |0 |0 |0 |1 |
| 0          |0 |2 |1 |1 |
| 0          |2 |3 |3 |3 |
| 1          |1 |1 |3 |0 |
| 0          |1 |0 |1 |3 |

*GridDomain, nr of rows = 5, nr of cols = 5*

**proxgrid**

|          |          |          |          |          |
|---------:|---------:|---------:|---------:|---------:|
| **0**    | **0.18** | **0.23** | **0.18** | **0.18** |
| **0.18** | **0.26** | **0.35** | **0.35** | **0.35** |
| **0.24** | **0.35** | **0.53** | **0.53** | **0.53** |
| **0.18** | **0.26** | **0.35** | **0.53** | **0.35** |
| **0.12** | **0.18** | **0.26** | **0.35** | **0.53** |

*GridDomain, nr of rows = 5, nr of cols = 5*

## see also

- [[potential]]
- [[potential with kernel]]