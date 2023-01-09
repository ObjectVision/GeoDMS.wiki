[Operators](https://en.wikipedia.org/wiki/Operator_(mathematics)) and [functions](https://en.wikipedia.org/wiki/Function_(mathematics)) are
used in expressions to calculate with [[data items|data item]] and or [literals](https://en.wikipedia.org/wiki/Literal_(computer_programming)).

## operators

An [[operator]] is a symbolic presentation of a function to be applied on [operands](https://en.wikipedia.org/wiki/Operand).

## functions

Functions express dependences between items. A function associates a single output to each input element. Functions in the GeoDMS are categorized in the following function groups:

-   **[[Arithmetic|Arithmetic functions]]**: basic [mathematical functions](https://en.wikipedia.org/wiki/Mathematics), like [[add]], [[divide|div]] or
[[sqrt]]
-   **[[Ordering|Ordering functions]]**: to compare/order data items like [[eq]], [[less than|lt]], [[argmax]] or [[sort]]
-   **[[Aggregation|Aggregation functions]]**: to aggregate data items to other domain units like [[sum]] or [[mean]]
-   **[[Conversion|Conversion functions]]**: to convert [[value types|value type]], round data items or use different notations
-   **[[Classify|Classify functions]]**: to classify [quantities](https://en.wikipedia.org/wiki/Quantity) to class units 
-   **[[Transcendental|Transcendental functions]]**: functions [transcending algebra](https://en.wikipedia.org/wiki/Transcendental_function),
    like [[exponent]] and [[logarithm]]
-   **[[Predicates|Predicates functions]]**: to check conditions, like [[IsDefined]] of [[IsNull]].
-   **[[Logical|Logical functions]]**: to provide basic comparisons, returning in boolean data items like [[iif]] or [[and]]
-   **[[Relational|Relational functions]]**: to relate data items of different domain units like [[lookup]] or [[rjoin]] or create new domain units like [[subset]] or [[unique]]
-   **[[Rescale|Rescale functions]]**: to scale data items to new distributions
-   **[[Constant|Constant functions]]**: to define constant values like [[pi]] or [[true]]
-   **[[Trigonometric|Trigonometric functions]]**: operate on angles like [[sine|sin]] or [[cosine|cos]].
-   **[[Geometric](Geometric functions]]**: geometric operations on [[points|point]], [[arcs|arc]] and/or [[polygons|polygon]]
-   **[[Network|Network functions]]**: to build and calculate [network topologies](https://en.wikipedia.org/wiki/Network_topology) like [[connect]] or     [[dijkstra|dijkstra_general]]
-   **[Grid](Grid_functions "wikilink")**: to calculate with [data
    items](data_item "wikilink") of [grid (two-dimensional)
    domains](Grid_Domain "wikilink"), like
    [potential](potential "wikilink") or
    [district](district "wikilink")
-   **[String](String_functions "wikilink")**: operate on data items
    with string [value types](value_type "wikilink") like
    [left](left "wikilink") or [strcount](strcount "wikilink")
-   **[File, Folder and
    Read](File,_Folder_and_Read_functions "wikilink")**: operate on
    files and folders, like [MakeDir](MakeDir "wikilink") or
    [storage_name](storage_name "wikilink")
-   **[Unit](Unit_functions "wikilink")**: to define and get
    information of [unit](unit "wikilink") items, like
    [range](range "wikilink") and [lowerbound](lowerbound "wikilink")
-   **[Matrix](Matrix_functions "wikilink")**: to perform
    [matrix](https://en.wikipedia.org/wiki/Matrix_(mathematics))
    calculations, like [matrix
    multiplication](matrix_multiplication "wikilink") or [matrix
    inverse](matrix_inverse "wikilink")
-   **[Sequence](Sequence_functions "wikilink")**: process [data
    items](data_item "wikilink") with one-dimensional
    [sequences](https://en.wikipedia.org/wiki/Sequence).
-   **[MetaScript](MetaScript_functions "wikilink")**:to generate
    script (like [for_each](for_each "wikilink")) or request
    information on [tree items](tree_item "wikilink") like
    [SubItem_PropValues](SubItem_PropValues "wikilink")
-   **[Allocation](Allocation_functions "wikilink")**: mainly used for
    [Land Use Allocation](Allocation "wikilink")
-   **[Miscellaneous](Miscellaneous_functions "wikilink")**: remaining
    functions not categorized in other groups, like
    [rnd_uniform](rnd_uniform "wikilink") or
    [PropValue](PropValue "wikilink")