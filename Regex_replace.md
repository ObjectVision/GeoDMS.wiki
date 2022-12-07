---
title: Regex replace
permalink: /Regex_replace/
---

*[Miscellaneous functions](/Miscellaneous_functions "wikilink")
regex_replace*

## syntax

-   regex_replace(*source*, *syntax*, *newvalues*, *optionalflag*)

## definition

regex_replace(*source*, *syntax*, *newvalues*, *optionalflag*) results
in a string [data item](/data_item "wikilink") in which the
**substrings** of the *source* [argument](/argument "wikilink") that
meet the *syntax* [argument](/argument "wikilink") are **replaced by**
the *newvalues* [argument](/argument "wikilink").

A fourth optional [argument](/argument "wikilink") **optionalflag** can
be configured to control how the *source* string is matched against the
*syntax* expressed by the *syntax* [argument](/argument "wikilink").

## description

regex_match uses the [boost 1.51
regex_match](https://www.boost.org/doc/libs/1_51_0/libs/regex/doc/html/boost_regex/ref/regex_match.html)
function. Click
[here](https://www.boost.org/doc/libs/1_51_0/libs/regex/doc/html/boost_regex/syntax/perl_syntax.html)
for valid regex syntax rules and semantics.

The fourth, *optionalflag* [argument](/argument "wikilink") is optional.
More information on this [argument](/argument "wikilink") can be found
[here](https://www.boost.org/doc/libs/1_51_0/libs/regex/doc/html/boost_regex/ref/match_flag_type.html).

In the [GeoDMS](/GeoDMS "wikilink") this
[argument](/argument "wikilink") is passed as a uint32
[parameter](/parameter "wikilink"), see the
[enumeration](https://en.wikipedia.org/wiki/Enumeration) of [regex
flags](/regex_flags "wikilink").

## applies to

-   [data items](/data_item "wikilink") *source*, *syntax* and
    *newvalues* with string [value type](/value_type "wikilink")
-   [parameter](/parameter "wikilink") *optionalflag* with uint32 [value
    type](/value_type "wikilink")

## since version

7.011

## example

[`parameter`](/parameter "wikilink")<string>` Text := dquote('Corop') + ';' +dquote('CoropLabel')";`

<span style="color:#008800">`// the following regex_replace function replaces double quoted headers`</span>
<span style="color:#008800">`// by the newvalue: 'NewLabel'`</span>

[`parameter`](/parameter "wikilink")<bool>` NewLabels := `**`regex_replace`**`(Text, '\"[^\"]*+\"',quote('NewLabel'));`

*result = 'NewLabel';'NewLabel*'

## see also

-   [regex_match](/regex_match "wikilink")
-   [regex_search](/regex_search "wikilink")
-   [replace](/replace "wikilink")