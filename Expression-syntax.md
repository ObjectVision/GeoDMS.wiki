## how to configure

[[Expressions|expression]] can be configured in two ways:

### advised syntax

The advised syntax (since version 7.105) is to configure an expression after the combination of a colon and an equals sign (:=). 
Expressions are not quoted in this syntax.

See the following examples:

```
attribute<NrHa>   ForestAndNature (rdc_100l) := LandUseClass/Forest + LandUseClass/Nature;
unit<float32>     meter                      := BaseUnit('m', float32);
parameter<string> capitol                    := 'Amsterdam';
parameter<meter>  marathon                   := 42195[meter];
```

### original syntax

The original syntax (and only syntax until GeoDMS Version 7.104) is to configure an expression with the "expr" [[property]]. With this syntax expressions are always configured between double quotes ("").

See the following examples:
```
attribute<NrHa>   ForestAndNature (rdc_100l) : expr = "LandUseClass/Forest + LandUseClass/Nature";
unit<float32>     m                          : expr = "BaseUnit('m', float32)";
parameter<string> capitol                    : expr = "'Amsterdam'";
parameter<meter>  marathon                   : expr = "42195[meter]";
```

This syntax is still valid, but the new syntax is advised since GeoDMS version 7.105 as:

1.  It is shorter.
2.  It is better understood by grammar configuration files, for example in Notepad++ or Crimson Editor.
3.  Double quotes in strings can be used without indirections.

## components

Expressions consist of one or a combination of the following components:

1.  references to other [[tree items|tree item]], such as data items and units, see example 1
2.  [[Operators and functions]], see example 1,2,4
3.  [[literals|Literal]], see example 3 and 4

Each of these is described on [[Expression elements|Expression-elements]].