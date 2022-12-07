---
title: AsItemName
permalink: /AsItemName/
---

*[String functions](/String_functions "wikilink") AsItemName*

## syntax

-   *AsItemName*(*string_dataitem*)

## definition

AsItemName(*string_dataitem*) results in the conversion from string
[argument](/argument "wikilink") *string_dataitem* to a valid [tree item
name](/tree_item_name "wikilink").

Invalid characters (including spaces) are replaced by underscores.
Multiple underscores behind each other are replaced by one underscore.

If the string starts with a numeric character, an underscore is used as
first character.

## applies to

[data items](/data_item "wikilink") with string [value
type](/value_type "wikilink")

## conditions

[argument](/argument "wikilink") *string_dataitem* must be [utf8
encoded](https://en.wikipedia.org/wiki/UTF-8) (default).

## since version

7.412

## example

[`parameter`](/parameter "wikilink")<string>` ValidItemName := `**`AsItemName`**`(a);`

|                |                       |
|----------------|-----------------------|
| a              | **ValidItemName**     |
| '12&e @b naam' | **'_12_e_@b_naam**' |