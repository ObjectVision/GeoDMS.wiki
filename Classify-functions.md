Classify [[functions|operators and functions]] are used to classify the [[values units|values unit]] of [[data items|data item]] to [[class units|Classification]]. This can be useful, e.g. to present data in a map view.

- [[classify]]

- [[ClassifyEqualCount]]
- [[ClassifyEqualInterval]]
- [[ClassifyUniqueValues]]
- [[ClassifyJenksFisher]]
- [[ClassifyNonzeroJenksFisher]]
- [[ClassifyNonzeroEqualCount]] - *[[ClassifyEqualCount]] with 0 as a compulsory class break, on the negative and the positive values separately*
- [[ClassifyNonzeroEqualInterval]] - *[[ClassifyEqualInterval]] with 0 as a compulsory class break, on the negative and the positive values separately*
- [[ClassifyLogInterval]]

- [[weeded_counts]] - *the value-count table these functions classify*

Each of the classify functions also has a three argument form that takes such a value-count table, calculated once with [[weeded_counts]], instead of the data item itself. See [[weeded_counts]] for when that is useful, for how the two forms can differ and for the conditions on a table from another source.