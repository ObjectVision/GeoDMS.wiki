---
title: Expression syntax
permalink: /Expression_syntax/
---

## how to configure

[Expressions](/expression "wikilink") can be configured in two ways.

### advised syntax

The advised syntax (since version 7.105) is to configure an
[expression](/expression "wikilink") after the combination of a colon
and an equals sign (:=). [Expressions](/expression "wikilink") are not
quoted in this syntax.

See the following examples:

[`attribute`](/attribute "wikilink")` `<NrHa>`  ForestAndNature (rdc_100l) := LandUseClass/Forest + LandUseClass/Nature;`
[`unit`](/unit "wikilink")<float32>`     meter                      := baseunit('m', float32);`
[`parameter`](/parameter "wikilink")<string>` capitol                    := 'Amsterdam';`
[`parameter`](/parameter "wikilink")`<meter>  marathon                   := 42195[meter];`

### original syntax

The original syntax (and only syntax until [GeoDMS](/GeoDMS "wikilink")
Version 7.104) is to configure an [expression](/expression "wikilink")
with the "expr" [property](/property "wikilink"). With this syntax
[Expressions](/expression "wikilink") are always configured between
double quotes ("").

See the following examples:

[`attribute`](/attribute "wikilink")` `<NrHa>`  ForestAndNature (rdc_100l) : expr = "LandUseClass/Forest + LandUseClass/Nature";`
[`unit`](/unit "wikilink")<float32>`     m                          : expr = "baseunit('m', float32)";`
[`parameter`](/parameter "wikilink")<string>` capitol                    : expr = "'Amsterdam'";`
[`parameter`](/parameter "wikilink")`<meter>  marathon                   : expr = "42195[meter]";`

This syntax is still valid, but the new syntax is advised since
[GeoDMS](/GeoDMS "wikilink") Version 7.105 as:

1.  It is shorter.
2.  It is better understood by grammar configuration files for example
    in Crimson Editor.
3.  Double quotes in strings can be used without indirections.

## components

[Expressions](/expression "wikilink") consist of one or a combination of
the following components:

1.  other [data items](/data_item "wikilink"), see example 1
2.  [operators and functions](/Operators_and_functions "wikilink"), see
    example 1,2,4
3.  constants, see example 3 and 4