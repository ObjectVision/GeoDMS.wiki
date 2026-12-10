*[[String functions]] concat_table*

## syntax

- concat_table(*a*, *b*, ..., *n*, *separator*)

## definition

concat_table(*a*, *b*, ..., *n*, *separator*) results in a string [[parameter]] with, for each element, the text of [[concat]](*a*, *b*, ..., *n*), separated by the *separator* [[argument]].

## description

concat_table gives the same text as `asList(concat(a, b, ..., n), separator)`, without the attribute with the text of every row in between. It is meant for writing a table to a delimited [[ASCII file|ASCII Files]], see [[TableComposer|TableComposer (write ascii file)]]. concat_table is available from GeoDMS version 20.32.0.

As in [[asList]], an element whose text is empty is left out, together with its separator. A row with separators between its fields is never empty, so a row with missing fields stays in the text, with empty fields.

concat_table reads the [[tiles|tile]] of its arguments in order. It writes several tiles at the same time, at most as many tiles as GeoDMS processes in parallel, and takes each tile of every argument once and lets it go when its rows are written. At the end the texts of the tiles are copied into one string, so at that moment the text is in memory twice.

GeoDMS calculates `asList(concat(a, b, ..., n), separator)` as concat_table, also when asList reads an attribute whose calculation rule is a concat. A configuration therefore does not need to call concat_table by name to get it.

## applies to

- [[data items|data item]] *a* to *n* with a string, numeric, bool or point [[value type]]
- [[parameter]] *separator* with value type string

## conditions

1. The [[domain units|domain unit]] of *a* to *n* must match or be [[void]].
2. The last argument is the separator and must be a parameter<string>.

## since version

20.32.0

## example

```
parameter<string> Table := concat_table(Shop/name, ';', Shop/price, '\n');
```

| Shop/name | Shop/price |
|-----------|-----------:|
| 'Bakery'  | 1.5        |
| 'Butcher' | null       |
| null      | 3.25       |
| 'Florist' | 12         |

*Shop, nr of rows = 4*

result:

```
Bakery;1.5
Butcher;
;3.25
Florist;12
```

## see also

- [[concat]]
- [[asList]]
- [[TableComposer|TableComposer (write ascii file)]]
