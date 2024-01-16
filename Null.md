*[[Constant functions]] null*

The keyword Null is used in the GeoDMS to indicate [missing data](https://en.wikipedia.org/wiki/Missing_data).

The constant: null_<I>suffix</I> can be used in expressions, it is important to use the version with the correct [[value type]], see the following table:

| <sup>**Value type**</sup> | <sup>**Name**</sup> |
| :--                       | :--                 |
| <sup>[[uint8]]</sup>      | <sup>null_b</sup>   |
| <sup>[[uint16]]</sup>     | <sup>null_w</sup>   |
|<sup>[[uint32]]</sup>      | <sup>null_u</sup>   |
|<sup>[[uint64]]</sup>      | <sup>null_u64</sup> |
|<sup>[[int8]]</sup>        | <sup>null_c</sup>   |
|<sup>[[int16]]</sup>       | <sup>null_s</sup>   |
|<sup>[[int32]]</sup>       | <sup>null_i</sup>   |
|<sup>[[int64]]</sup>       | <sup>null_i64</sup> |
|<sup>[[float32]]</sup>     | <sup>null_f</sup>   |
|<sup>[[float64]]</sup>     | <sup>null_d</sup>   |
|<sup>[[spoint]]</sup>      | <sup>null_sp</sup>  |
|<sup>[[wpoint]]</sup>      | <sup>null_wp</sup>  |
|<sup>[[ipoint]]</sup>      | <sup>null_ip</sup>  | 
|<sup>[[upoint]]</sup>      | <sup>null_up</sup>  |
|<sup>[[fpoint]]</sup>      | <sup>null_fp</sup>  |
|<sup>[[dpoint]]</sup>      | <sup>null_dp</sup>  |

## syntax

- null_<I>suffix</I>

## definition

null_<I>suffix</I> results in the null data value for the [[value type]] defined by the suffix.

## applies to

[[data item]] with the value type defined by the suffix.  

## since

version 14.3.0

## example

<pre>
parameter&lt;float32&gt; param_null_f := <B>null_f</B>;
</pre>

result: param_null_f = null