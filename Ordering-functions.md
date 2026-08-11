Ordering [[functions|operators and functions]] are used to compare or order [[data items|data item]]:

- [[equals|eq]] (==)
- [[equals or both values null|Eq_or_both_null]]
- [[float_isNearby]]
- [[less than|lt]] (\<)
- [[less than or left side has null values|lt_or_lhs_null]]
- [[less than or equals to|le]] (\<=)
- [[less than or equals to or left side has null values|le_or_lhs_null]]
- [[greater than|gt]] (>)
- [[greater than or right side has null values|gt_or_rhs_null]]
- [[greater than or equals to|ge]] (>=)
- [[greater than or equal to or right side has null values|ge_or_rhs_null]]
- [[not equals|ne]] (\<\>)
- [[not equals or one side has null values|ne_or_one_null]]

<!-- -->

- [[argmax]] - *the order number of the argument with the highest value*
- argmax_uint16 - *is the [[argmax]] variant resulting in a uint16 data item*
- argmax_uint8 - *is the [[argmax]] variant resulting in a uint8 data item*
- argmax_alldefined_uint16 - *is the [[argmax_alldefined]] variant resulting in a uint16 data item*
- argmax_alldefined_uint8 - *is the [[argmax_alldefined]] variant resulting in a uint8 data item*
- argmax_ifdefined_uint16 - *is the [[argmax_ifdefined]] variant resulting in a uint16 data item*
- argmax_ifdefined_uint8 - *is the [[argmax_ifdefined]] variant resulting in a uint8 data item*
- argmax_uint8_16 - *versions of the [[argmax]] function resulting in a uint8/16 data item*
- [[argmax_alldefined]] - *variant of the [[argmax]] with defined values for all defined arguments*
- argmax_alldefined_uint8_16 - *versions of the [[argmax_alldefined]] function resulting in a uint8/16 data item*
- [[argmax_ifdefined]] - *variant of the [[argmax]] with defined values for any defined arguments*
- argmax_ifdefined_uint8_16 - *versions of the [[argmax_ifdefined]] function resulting in a uint8/16 data item*

<!-- -->

- [[argmin]] - *the order number of the argument with the lowest value*
- argmin_uint16 - *is the [[argmin]] variant resulting in a uint16 data item*
- argmin_uint8 - *is the [[argmin]] variant resulting in a uint8 data item*
- argmin_alldefined_uint16 - *is the [[argmin_alldefined]] variant resulting in a uint16 data item*
- argmin_alldefined_uint8 - *is the [[argmin_alldefined]] variant resulting in a uint8 data item*
- argmin_ifdefined_uint16 - *is the [[argmin_ifdefined]] variant resulting in a uint16 data item*
- argmin_ifdefined_uint8 - *is the [[argmin_ifdefined]] variant resulting in a uint8 data item*
- argmin_fast - *[[argmin]] without null-checking (use only on fully defined data)*
- argmax_fast - *[[argmax]] without null-checking (use only on fully defined data)*
- min_elem_fast - *[[min_elem]] without null-checking (use only on fully defined data)*
- max_elem_fast - *[[max_elem]] without null-checking (use only on fully defined data)*
- argmin_uint8_16 - *versions of the [[argmin]] function resulting in a uint8/16 data item*
- [[argmin_alldefined]] - *variant of the [[argmin]] with defined values for all defined arguments*
- argmin_alldefined_uint8_16 - *versions of the [[argmin_alldefined]] function resulting in a uint8/16 data item*
- [[argmin_ifdefined]] - *variant of the [[argmin]] with defined values for any defined arguments*
- argmin_ifdefined_uint8_16 - *versions of the [[argmin_ifdefined]] function resulting in a uint8/16 data item*

<!-- -->

- [[max_elem]] - *the highest value of the arguments*
- [[max_elem_alldefined]] - *variant of the [[max_elem]] with defined values for all defined arguments*
- [[max_elem_ifdefined]] - *variant of the [[max_elem]] with defined values for any defined arguments*

<!-- -->

- [[min_elem]] - *the lowest value of the arguments*
- [[min_elem_alldefined]] - *variant of the [[min_elem]] with defined values for all defined arguments*
- [[min_elem_ifdefined]] - *variant of the [[min_elem]] with defined values for any defined arguments*

<!-- -->

See also: [[Aggregation functions]] for [[min]] and [[max]]

- [[median]]

<!-- -->

- [[sort]] - *order the values*
- [[reverse]] - *reverse the order of values*