*[[String functions]] concat*

## syntax

- concat(*a*, *b*, ..., *n*)

## definition

concat(*a*, *b*, ..., *n*) results in a string [[data item]] with, for each element, the text of its [[arguments|argument]] written after each other, in which a null value is written as nothing.

## description

concat is the way to build a line of text from several fields, such as a row of a csv file. It differs from [[concatenation]] with + in two ways:

1. A null argument does not make the result null. With + a row with one missing field becomes null, and [[asList]] then leaves the whole row out; with concat the row keeps its other fields and the missing field is empty.
2. An argument does not have to be a string. A number, a boolean or a point is written as `string()` writes it, so a row needs no `string()` per field.

concat writes each element once, with all its pieces, where a chain of + makes an intermediate attribute for every +. For a [[tiled|tile]] domain, a tile of the result is made when it is read, from the same tile of every argument.

concat without arguments results in the empty string parameter.

When the result of concat is read by [[asList]], as in `asList(concat(a, ';', b), '\n')`, GeoDMS calculates it as [[concat_table]], which writes the text without first building an attribute with the text of every row. This also applies when asList reads an attribute whose calculation rule is a concat.

## applies to

[[data items|data item]] with a string, numeric, bool or point [[value type]]

## conditions

The [[domain units|domain unit]] of all arguments must match or be [[void]]. [[Literals|literal]] and [[parameters|parameter]], such as a separator, are repeated for every element.

## since version

20.32.0 for arguments of other value types than string. Earlier versions offer concat over string arguments only, with the same result.

## example

```
attribute<string> Row (Shop) := concat(Shop/name, ';', Shop/price, ';', Shop/open);
```

| Shop/name | Shop/price | Shop/open | **Row**                 |
|-----------|-----------:|-----------|-------------------------|
| 'Bakery'  | 1.5        | True      | **'Bakery;1.5;True'**   |
| 'Butcher' | null       | True      | **'Butcher;;True'**     |
| null      | 3.25       | True      | **';3.25;True'**        |
| 'Florist' | 12         | False     | **'Florist;12;False'**  |

*Shop, nr of rows = 4*

## see also

- [[concat_table]]
- [[concatenation]]
- [[asList]]
- [[TableComposer|TableComposer (write ascii file)]]
