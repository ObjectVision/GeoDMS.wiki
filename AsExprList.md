*[[String functions]] AsExpr(ession)List*

## syntax

- asExprList(*string_dataitem*)
- asExprList(*string_dataitem*, *relation*)

## definition

- asExprList(*string_dataitem*) results in a string [[parameter]] with **all values** of *string_dataitem*, **semicolon delimited** and **single quoted**.
- asExprList(*string_dataitem*, *relation*) results in a string [[attribute]] with all values of *string_dataitem*, semicolon delimited and single quoted, grouped by the *[[relation]]* [[argument]]. The [[domain unit]] of the resulting attribute is the [[values unit]] of the *relation*.

## applies to

- [[data item]] *string_dataitem* with string [[value type]]
- relation with value type of the group CanBeDomainUnit

## conditions

The domain units of arguments *string_dataitem* and *relation* must match.

**Since GeoDMS 20.22.1** asExprList leaves a [[null]] value out, and **asExprList_with_null** writes it as the expression of the null value of its [[value type]]: `null_i` for int32, `null_str` for a string, and so on, so that the list parses back. The int32 values [3, null, 1] give `3;1` with asExprList and `3;null_i;1` with asExprList_with_null. Before, both forms wrote every value, a null number as `null` and a null string as `''`; a configuration that relied on asExprList listing nulls should use asExprList_with_null.

## example
```
1. parameter<string> CityListParam := asExprList(City/Name);
result = 'Groningen';'Delfzijl';'Winschoten';'Leeuwarden';'Dokkum';'Bolsward';'Emmen';'Assen';'Hoogeveen'

2. attribute<string> CityList (Region) := asExprList(City/Name, City/Region_rel);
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

| **CityList**                                |
|---------------------------------------------|
| **'Groningen';'Delfzijl';'Winschoten'**     |
| **'Leeuwarden';'Dokkum';'Bolsward'**        |
| **'Emmen';'Assen';'Hoogeveen'**             |

*domain Region nr of rows = 3*

## see also

- [[AsList]]
- [[AsItemList]]
- [[AsDataString]]