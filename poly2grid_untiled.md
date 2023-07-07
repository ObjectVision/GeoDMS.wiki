*[[Geometric functions]] poly2grid_untiled*

[[images/Poly2grid_w400.png]]

## syntax

- poly2grid_untiled(*polygon_data_item*, *gridunit*)

## definition

The poly2grid function results in **[[grid]] [[data item]] with a [[relation]] to the [[domain unit]]** of the *polygon_data_item*

The resulting data item has:

- as [[values unit]] the [[domain unit]] of the *polygon_data_item* [[argument]]
- as [[domain unit]] the *gridunit* argument

## description

This function is the same as [[poly2grid]], but directly on shadow_tile.
It will take longer to calculate and use more memory, but uses less CPU time and the results are independent from the actual tiling.

## applies to

- data item *polygon_data_item* with a wpoint, spoint, upoint, ipoint, fpoint or dpoint [[value type]]
- [[unit]] *gridunit* with a wpoint, spoint upoint, ipoint, fpoint, dpoint value type

## conditions

1. The [[composition type|composition]] type of the *polygon_data_item* needs to be polygon.
2. The [[domain unit]] of the *polygon_data_item* must be of value type uint32.

## since version

8.7.0

## example

<pre>
attribute&lt;source/district&gt; DistrictGrid (gridunit/gridcel_10m) := 
   <B>poly2grid_untiled(</B>Source/District/border, gridunit/gridcel_10m<B>)</B>;
</pre>

## see also

- [[poly2grid]]
