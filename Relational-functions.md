Relational [functions](Operators_and_functions "wikilink") are used to
relate [data items](data_item "wikilink") of different [domain
units](domain_unit "wikilink") like [lookup](lookup "wikilink") or
[rjoin](rjoin "wikilink") or create new [domain
units](domain_unit "wikilink") like [subset](subset "wikilink") or
[unique](unique "wikilink")

-   [id](id "wikilink") - *index numbers*
-   [mapping](mapping "wikilink") - *to map attributes between domain
    units*

<!-- -->

-   [lookup](lookup "wikilink") - *using a relation to find the
    relevant entries*
-   [rlookup](rlookup "wikilink") - *using a foreign key attribute to
    make a relation*
-   [rjoin](rjoin "wikilink") - *using a foreign key to find the
    relevant entries, combining lookup and rlookup*
-   [join_equal_values](join_equal_values "wikilink") - *find all
    combinations of A and B wherfe A.x_rel is equal to B.x_rel*

<!-- -->

-   [index](index "wikilink") - *an index number based on a sort order*
-   [direct_index](direct_index "wikilink")

<!-- -->

-   [invert](invert "wikilink") - *inverts a relation*

<!-- -->

-   [[subset]] and [[select_orgrel]] - *configures a new unit, based on a
    condition*
-   [[select_many]] - *configures a new unit, based on a
    condition*
-   [[select_afew]] - *configures a new unit, based on a
    condition*
-   [select_unit](select_unit "wikilink") and
    [select_data](select_data "wikilink") similar to subset, but faster
    and less memory intensive in case of dense subsets.
-   [unique](unique "wikilink") - *configures a new unit, based on the
    unique values*
-   [union](union "wikilink") - *obsolete, only in use for backward
    compatibility*
-   [union_unit](union_unit "wikilink") - *configures a new unit, based
    on the union of other units*
-   [union_unit_
    uint8_16_32_64](union_unit_uint8_16_32_64 "wikilink") - *configures
    a new unit, based on the union of other units, with a uint8_16_32_64
    values unit*
-   [union_data](union_data "wikilink") - *configures a new attribute,
    based on the union of other data items*
-   [combine](combine "wikilink") - *configures a new unit, based on
    the Cartesian product of other units*
-   [combine_ uint8_16_32_64](combine_uint8_16_32_64 "wikilink") -
    *configures a new unit, based on the Cartesian product of other
    units, with a uint8_16_32_64 values unit*
-   [combine_data](combine_data "wikilink") - *configures a new
    attribute, based on the Cartesian product of other data items*

<!-- -->

-   [merge](merge "wikilink") - *merges the values of a data item,
    based on an option data item*

<!-- -->

-   [overlay](overlay "wikilink") *- an uint16 domain unit with the
    unique values of multiple grid attributes*
-   [overlay32](overlay32 "wikilink") *- an uint32 domain unit with the
    unique values of multiple grid attributes*