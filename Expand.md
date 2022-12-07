---
title: Expand
permalink: /Expand/
---

*[String functions](/String_functions "wikilink") expand*

## syntax

-   expand(*item*, *placeholderString*)

## definition

expand(*item*, *placeholderString*) results in a string
[parameter](/parameter "wikilink") with the **expanded value** of the
*placeholderString* in the context of the *item*
[argument](/argument "wikilink").

## description

Expansion means placeholders are replaced by (sub)folders on the local
machine. See [folders and
placeholders](/Folders_and_Placeholders "wikilink") for more information
on placeholders.

## applies to

-   [tree item](/tree_item "wikilink") *item*
-   string [parameter](/parameter "wikilink") *placeholderString*:

## since version

5.60

## example

[`parameter`](/parameter "wikilink")<string>` LocalDataProjDir := `**`expand`**`(. ,'%localDataProjDir%');`

*result: LocalDataDir = 'C:/LocalData/operator' (or based on the value
of another %localDataProjDir% configured)*