*[[Miscellaneous functions]] regex_search*

## syntax

- regex_search(*source*, *searchsyntax* , *optionalflag*)

## definition

regex_search(*source*, *searchsyntax* , *optionalflag*) results in a string [[data item]] with a substring of the *source* [[argument]] that meets the searchsyntax argument.

A third optional argument *optionalflag* can be configured to control how the source string is matched against the syntax expressed by the *searchsyntax* argument.

## description

regex_search uses the [boost 1.51 regex_search](https://www.boost.org/doc/libs/1_51_0/libs/regex/doc/html/boost_regex/ref/regex_search.html) function. Click
[here](https://www.boost.org/doc/libs/1_51_0/libs/regex/doc/html/boost_regex/syntax/perl_syntax.html) for valid regex syntax rules and semantics.

The third, *optionalflag* argument is optional. More information on this argument can be found [here](https://www.boost.org/doc/libs/1_51_0/libs/regex/doc/html/boost_regex/ref/match_flag_type.html).

In the GeoDMS this argument is passed as a uint32 [[parameter]], see the [enumeration](https://en.wikipedia.org/wiki/Enumeration) of [[regex flags]].

**Since GeoDMS 20.22.0** the *optionalflag* argument is used. Before, regex_search ignored it and every call ran with the default flags, so a configuration that passed a flag got the result of the default.

## applies to

- data items *source* and *searchsyntax* with string [[value type]]
- parameter *optionalflag* with uint32 value type

## since version

7.011

## example
````
parameter<string> TextOk := dquote('Corop') + ';' + dquote('CoropLabel');
// the following regex_search function searches the TextOk
// parameter by the configured syntax

parameter<string> FindSubString := regex_search(TextOk,'"[^"]*+"',0); // result = "Corop"
````
## see also

- [[regex_match]]
- [[regex_replace]]