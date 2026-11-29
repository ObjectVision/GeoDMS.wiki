*[[Relational functions]] combine_unit_uint8, combine_unit_uint16, combine_unit_uint32, combine_unit_uint64*

Same as [[combine_uint8_16_32_64]], but without creating subitems.

The relations to the factors are available per element instead: for a relation *x_rel* to the combined unit, first_rel(*x_rel*), second_rel(*x_rel*) and on, or [[combine_rel]](*x_rel*, *position*). Build such a relation with [[combine_data]].
