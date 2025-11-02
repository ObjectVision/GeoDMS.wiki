*[[Aggregation functions]] frequency_table*

## syntax

- frequency_table(*a*, *relation*)

## definition


## description



## applies to

- attribute *a* with string value type.
- *relation* with value type of the group CanBeDomainUnit

## conditions



## since version


## example

```
attribute<string> freq_city_name (Region) := frequency_table(City/name, City/Region_rel);
```


## see also
