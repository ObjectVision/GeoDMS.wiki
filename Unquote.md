*[[String functions]] unquote*

## syntax

- unquote(*string_dataitem*)

## definition

unquote(*string_dataitem*) **removes single quotes** from the values of [[data item]] *string_dataitem*.

A value that does not begin and end with a single quote results in [[null]], and so does a value of one single quote character and nothing else.

## applies to

data item *string_dataitem* with string [[value type]]

## example

```
attribute<string> unquoteA (ADomain) := unquote(A);
```

| A                        | **unquoteA**           |
|--------------------------|------------------------|
| ''Test''                 | **'Test'**             |
| ''88hallo99''            | **'88hallo99'**        |
| ''+)''                   | **'+)'**               |
| ''twee woorden''         | **'twee woorden'**     |
| '' test met spatie''     | **' test met spatie'** |

*ADomain nr of rows = 5*

## see also
- [[quote]]
- [[undquote]]