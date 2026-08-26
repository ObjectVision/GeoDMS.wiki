*[[Geometric functions]] area*

![](images/area_function.png)

## syntax

- area(*polygon_data_item*, *valuesunit*)

## definition

area(*polygon_data_item*, *valuesunit*) calculates the **surface** of the polygon_data_item [[argument]], in the image the green hatched area.

The resulting [[values unit]] is configured as second argument.

## description

The resulting area values need to be positive; if the values are negative it means the order of points in the [[polygon]] [[geometry]] is not according to the following rules:

The order of points in a sequence needs to be clockwise for exterior bounds and counter clockwise for holes in polygons (right-hand-rule)

Beware that `area(g) < 0` is not a complete check on the point order. It is a single signed sum
over the whole sequence, so it only catches a feature whose rings are **all** in the wrong
direction; a multi-polygon where only one lake is turned the wrong way comes out too *large*
rather than negative. Use [[has_correct_winding]] to test the point order, and
[[fix_winding_order]] to repair it.

## applies to

- [[data item]] *polygon_data_item* with fpoint or dpoint [[value type]] and [[composition type|composition]] polygon.

## conditions

The [[metric]] of the [[values unit]] argument must match with the square of the metric of the coordinates in the coordinate system.

## example

```
attribute<m2> surface (district) := area(district/geometry, m2);
```

| district/geometry       | **surface** |
|-------------------------|-------------|
| {21: xy(113810; 403025) ...  | **1003100** |
| {17: xy(113269; 400990) ...  | **474460**  |
| {19: xy(115099; 401238) ... | **1246460** |

*domain district, nr of rows = 3*