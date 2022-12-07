---
title: Regex match
permalink: /Regex_match/
---

*[Miscellaneous functions](/Miscellaneous_functions "wikilink")
regex_match*

## syntax

-   regex_match(*source*, *syntax*, *optionalflag*)

## definition

regex_match(*source*, *syntax*, *optionalflag*) results in a boolean
[data item](/data_item "wikilink") indicating if the *source* [data
item](/data_item "wikilink") matches the *syntax* expressed by the
*syntax* [argument](/argument "wikilink").

A third optional [argument](/argument "wikilink") *optionalflag* can be
configured to control how the source string is matched against the
*syntax* expressed by the *syntax* [argument](/argument "wikilink").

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

-   [data items](/data_item "wikilink") *source* and *syntax* with
    string [value type](/value_type "wikilink")
-   [parameter](/parameter "wikilink") *optionalflag* with uint32 [value
    type](/value_type "wikilink")

## since version

7.011

## example

[`parameter`](/parameter "wikilink")<string>` Text  := dquote('Corop') + ';' + dquote('CoropLabel');`
[`parameter`](/parameter "wikilink")<string>` Quote :=  quote('Corop') + ';' +  quote('CoropLabel');`
[`parameter`](/parameter "wikilink")<string>` Comma := dquote('Corop') + ',' + dquote('CoropLabel');`

<span style="color:#008800">` // the following regex_match functions check if the text parameters only`</span>
<span style="color:#008800">` // contain double quoted column names separated by semicolons `</span>
<span style="color:#008800">` // and no other characters`</span>

[`parameter`](/parameter "wikilink")<bool>` T := `**`regex_match`**`(text,  '\"[^\"]*+\"(;\"[^\"]*+\")*+'); `*`result`` ``=`` ``True`*
[`parameter`](/parameter "wikilink")<bool>` Q := `**`regex_match`**`(quote, '\"[^\"]*+\"(;\"[^\"]*+\")*+'); `*`result`` ``=`` ``False`` ``(due`` ``to`` ``single`` ``quotes)`*
[`parameter`](/parameter "wikilink")<bool>` C := `**`regex_match`**`(comma, '\"[^\"]*+\"(;\"[^\"]*+\")*+'); `*`result`` ``=`` ``False`` ``(due`` ``to`` ``comma)`*

## see also

-   [regex_search](/regex_search "wikilink")
-   [regex_replace](/regex_replace "wikilink")