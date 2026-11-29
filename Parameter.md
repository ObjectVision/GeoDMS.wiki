Parameters are [[data items|data item]] referring to one value. No [[domain unit]] needs to be configured.

## syntax

```
parameter<values unit> name := expression;
```

A parameter definition starts with the keyword `parameter`, followed by its [[values unit]] between the less than (\<) and greater than (>) characters and its name. Its value is often configured as an [[expression]], as in the example, but other [[properties|property]] can be configured as well. A [semicolon (;)](https://en.wikipedia.org/wiki/Semicolon) ends the definition.

## example
```
parameter<periods> nrPeriods  := 4;
parameter<string>  RegionName := "Europe";
```