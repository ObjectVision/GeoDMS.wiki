---
title: Special characters
permalink: /Special_characters/
---

*[Configuration examples](/Configuration_examples "wikilink") Special
characters*

## escape characters

In the [GeoDMS](/GeoDMS "wikilink") [escape
characters](https://en.wikipedia.org/wiki/Escape_character) can be used
to configure special characters, see the examples:

[`parameter`](/parameter "wikilink")<string>` SingleQuote := '\''';`
[`parameter`](/parameter "wikilink")<string>` DoubleQuote := '\"'; `<span style="color:#008800">`// The double quote with an escape character is needed in the expression syntax with expr = "..", as the double quote is also used in this syntax to indicate the start and end of the expression.`</span>
[`parameter`](/parameter "wikilink")<string>` tab         := '\t';`
[`parameter`](/parameter "wikilink")<string>` newline     := '\n';`

## missing data

Missing data (null values) can be configured, based on the [value
types](/Value_Types "wikilink"), in different ways, see the examples:

`   `[`parameter`](/parameter "wikilink")<uint32>` null_u32    := 4294967295; `
`or `[`parameter`](/parameter "wikilink")<uint32>` null_u32    := 0 / 0; `<span style="color:#008800">`// The null value for uint32 is used as transparent color in items with color `[`visualisation`` ``styles`](/Visualisation_Style "wikilink")`.`</span>
`   `[`parameter`](/parameter "wikilink")<uint8>`  null_u8     := 255b;`
`or `[`parameter`](/parameter "wikilink")<uint32>` null_u8     := 0b / 0b;`
`   `[`parameter`](/parameter "wikilink")<string>` null_string := string(0 / 0);`

    parameter<string> emptystring := '';

The emptystring [parameter](/parameter "wikilink") does not configure a
null value, but a string with no characters.