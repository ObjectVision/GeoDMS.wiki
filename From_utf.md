---
title: From utf
permalink: /From_utf/
---

*[String functions](/String_functions "wikilink") from_utf*

## syntax

-   from_utf(*string_dataitem*)

## definition

from_utf(*string_dataitem*) results in the conversion from string
[argument](/argument "wikilink") *string_dataitem*, [utf8
encoded](https://en.wikipedia.org/wiki/UTF-8), to the [basic **ASCII**
character set (first 128 codes)](https://en.wikipedia.org/wiki/ASCII).

The last column in the example presents the resulting character for each
special character.

## description

The from_utf function can be used in string comparisons, for instance to
compare addresses in which special characters can be ignored.

## applies to

[data items](/data_item "wikilink") with string [value
type](/value_type "wikilink")

## conditions

[argument](/argument "wikilink") *string_dataitem* must be [utf8
encoded](https://en.wikipedia.org/wiki/UTF-8) (default).

## since version

7.130

## example

[`attribute`](/attribute "wikilink")<string>` from_utf (TextDomain) := `**`from_utf`**`(a);`

<table>
<tbody>
<tr class="odd">
<td><p>a</p></td>
<td><p>b</p></td>
<td><p>c</p></td>
<td><p>d</p></td>
<td><p>e</p></td>
<td><p>f</p></td>
<td><p>g</p></td>
<td></td>
<td><p><strong>from_utf</strong></p></td>
</tr>
<tr class="even">
<td><p>À</p></td>
<td><p>Á</p></td>
<td><p>Â</p></td>
<td><p>Ä</p></td>
<td><p>Ã</p></td>
<td><p>Å</p></td>
<td><p>Æ</p></td>
<td><p><strong>A</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>à</p></td>
<td><p>á</p></td>
<td><p>â</p></td>
<td><p>ä</p></td>
<td><p>ã</p></td>
<td><p>å</p></td>
<td><p>æ</p></td>
<td><p><strong>a</strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Ç</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td><p><strong>C</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>ç</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td><p><strong>c</strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>È</p></td>
<td><p>É</p></td>
<td><p>Ê</p></td>
<td><p>Ë</p></td>
<td></td>
<td></td>
<td></td>
<td><p><strong>E</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>è</p></td>
<td><p>é</p></td>
<td><p>ê</p></td>
<td><p>ë</p></td>
<td></td>
<td></td>
<td></td>
<td><p><strong>e<br />
</strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Ì</p></td>
<td><p>Í</p></td>
<td><p>Î</p></td>
<td><p>Ï</p></td>
<td></td>
<td></td>
<td></td>
<td><p><strong>I</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>ì</p></td>
<td><p>í</p></td>
<td><p>î</p></td>
<td><p>ï</p></td>
<td><p>ï</p></td>
<td></td>
<td></td>
<td><p><strong>i</strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Ñ</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td><p><strong>N</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>ñ</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td><p><strong>n</strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Ò</p></td>
<td><p>Ó</p></td>
<td><p>Ô</p></td>
<td><p>Ö</p></td>
<td><p>Õ</p></td>
<td><p>Ø</p></td>
<td><p>Œ</p></td>
<td><p><strong>O</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>ò</p></td>
<td><p>ó</p></td>
<td><p>ô</p></td>
<td><p>ö</p></td>
<td><p>õ</p></td>
<td><p>ø</p></td>
<td><p>œ</p></td>
<td><p><strong>o</strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Ù</p></td>
<td><p>Ú</p></td>
<td><p>Û</p></td>
<td><p>Ü</p></td>
<td></td>
<td></td>
<td></td>
<td><p><strong>U</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>ù</p></td>
<td><p>ú</p></td>
<td><p>û</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td><p><strong>u</strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Ý</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td><p><strong>Y</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>ý</p></td>
<td><p>ÿ</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td><p><strong>y</strong></p></td>
<td></td>
</tr>
</tbody>
</table>

*TextDomain, nr of rows = 16*