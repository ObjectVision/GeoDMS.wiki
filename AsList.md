*[[String functions]] AsList*

## syntax

- asList(*string_dataitem*, *separator*)
- asList(*string_dataitem*, *separator*, *relation*)

## definition

- asList(*string_dataitem*, *separator*) results in a string [[parameter]] with **all values** of *string_dataitem*, separated by the ***separator***     [[argument]].
- asList(*string_dataitem*, *separator*, *relation*) results in a string [[attribute]] with all values of *string_dataitem*, separated by the *separator*
argument, grouped by the *[[relation]]* argument. The [[domain unit]] of the resulting attribute is the [[values unit]] of the *relation*.

## description

Null values and empty strings of *string_dataitem* are left out, together with their separator. A row of a table built with [[concatenation]] (+) is null when one of its fields is null, and then disappears from the list; build such rows with [[concat]], which writes a null field as nothing.

GeoDMS calculates `asList(concat(a, b, ..., n), separator)` as [[concat_table]], which writes the text without first building an attribute with the text of every row. This also applies when asList reads an attribute whose calculation rule is a concat. This applies only to the form without *relation*.

## applies to

- [[data items|data item]] *string_dataitem* and *separator* with string [[value type]]
- relation with value type of the group CanBeDomainUnit

## conditions

The domain units of arguments *string_dataitem* and *relation* must match.

The *separator* must have one value: a [[literal]] or a parameter.

## example
```
1. parameter<string> CityListParam := asList(City/Name, ';');  
result = 'Groningen;Delfzijl;Winschoten;Leeuwarden;Dokkum;Bolsward;Emmen;Assen;Hoogeveen'

2. attribute<string> CityList (Region) := asList(City/Name, ';', City/Region_rel);
```

| City/Name    | City/Region_rel |
|--------------|----------------:|
| 'Groningen'  | 0               |
| 'Delfzijl'   | 0               |
| 'Winschoten' | 0               |
| 'Leeuwarden' | 1               |
| 'Dokkum'     | 1               |
| 'Bolsward'   | 1               |
| 'Emmen'      | 2               |
| 'Assen'      | 2               |
| 'Hoogeveen'  | 2               |

*domain City, nr of rows = 9*

| **CityList**                        |
|-------------------------------------|
| **'Groningen;Delfzijl;Winschoten'** |
| **'Leeuwarden;Dokkum;Bolsward'**    |
| **'Emmen;Assen;Hoogeveen'**         |

*domain Region, nr of rows = 3*

## see also

- [[concat]]
- [[concat_table]]
- [[AsExprList]]
- [[AsItemList]]
- [[AsDataString]]