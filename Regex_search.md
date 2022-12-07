---
title: Regex search
permalink: /Regex_search/
---

*[Miscellaneous functions](/Miscellaneous_functions "wikilink")
regex_search*

## syntax

-   regex_search(*source*, *searchsyntax* , *optionalflag*)

## definition

regex_search(*source*, *searchsyntax* , *optionalflag*) results in a
string [data item](/data_item "wikilink") with a substring of the
*source* [argument](/argument "wikilink") that meets the searchsyntax
[argument](/argument "wikilink").

A third optional [argument](/argument "wikilink") *optionalflag* can be
configured to control how the source string is matched against the
*searchsyntax* expressed by the *syntax*
[argument](/argument "wikilink").

## description

regex_match uses the [boost 1.51
regex_match](https://www.boost.org/doc/libs/1_51_0/libs/regex/doc/html/boost_regex/ref/regex_match.html)
function. Click
[here](https://www.boost.org/doc/libs/1_51_0/libs/regex/doc/html/boost_regex/syntax/perl_syntax.html)
for valid regex syntax rules and semantics.

The third, *optionalflag* [argument](/argument "wikilink") is optional.
More information on this [argument](/argument "wikilink") can be found
[here](https://www.boost.org/doc/libs/1_51_0/libs/regex/doc/html/boost_regex/ref/match_flag_type.html).

In the [GeoDMS](/GeoDMS "wikilink") this
[argument](/argument "wikilink") is passed as a uint32
[parameter](/parameter "wikilink"), see the
[enumeration](https://en.wikipedia.org/wiki/Enumeration) of [regex
flags](/regex_flags "wikilink").

## applies to

-   [data items](/data_item "wikilink") *source* and *searchsyntax* with
    string [value type](/value_type "wikilink")
-   [parameter](/parameter "wikilink") *optionalflag* with value type

## since version

7.011

## example

[`parameter`](/parameter "wikilink")<string>` TextOk := dquote('Corop') + ';' + dquote('CoropLabel');`
<span style="color:#008800">` // the following regex_search function searches the TextOk `</span>
<span style="color:#008800">` // parameter by the configured syntax `</span>
[`parameter`](/parameter "wikilink")<bool>` FindSubString := `**`regex_search`**`(Regex_match/TextOk,'\"[^\"]*+\"',0); result = "Corop"`

## see also

-   [regex_match](/regex_match "wikilink")
-   [regex_replace](/regex_replace "wikilink")