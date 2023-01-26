*[[Miscellaneous functions]] regex_replace*

## syntax

- regex_replace(*source*, *syntax*, *newvalues*, *optionalflag*)

## definition

regex_replace(*source*, *syntax*, *newvalues*, *optionalflag*) results in a string [[data item]] in which the **substrings** of the *source* [[argument]] that meet the *syntax* argument are **replaced by** the *newvalues* argument.

A fourth optional argument **optionalflag** can be configured to control how the *source* string is matched against the *syntax* expressed by the *syntax* argument.

## description

regex_match uses the [boost 1.51 regex_match](https://www.boost.org/doc/libs/1_51_0/libs/regex/doc/html/boost_regex/ref/regex_match.html)
function. Click [here](https://www.boost.org/doc/libs/1_51_0/libs/regex/doc/html/boost_regex/syntax/perl_syntax.html) for valid regex syntax rules and semantics.

The fourth, *optionalflag* argument is optional. More information on this argument can be found [here](https://www.boost.org/doc/libs/1_51_0/libs/regex/doc/html/boost_regex/ref/match_flag_type.html).

In the GeoDMS this argument is passed as a uint32 [[parameter]], see the [enumeration](https://en.wikipedia.org/wiki/Enumeration) of [[regex flags]].

## applies to

- data items *source*, *syntax* and *newvalues* with string value type 
- parameter *optionalflag* with uint32 [[value type]]

## since version

7.011

<details open> 
    <summary> 
      What is Lorem Ipsum?
    </summary>
      Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry's standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book. It has survived not only five centuries, but also the leap into electronic typesetting, remaining essentially unchanged. It was popularised in the 1960s with the release of Letraset sheets containing Lorem Ipsum passages, and more recently with desktop publishing software like Aldus PageMaker including versions of Lorem Ipsum.
</details>

## example
<pre>
parameter<string> Text := dquote('Corop') + ';' +dquote('CoropLabel')";`

<span style="color:#008800">`// the following regex_replace function replaces double quoted headers`</span>
<span style="color:#008800">`// by the newvalue: 'NewLabel'`</span>

[`parameter`](parameter "wikilink")<bool>` NewLabels := `**`regex_replace`**`(Text, '\"[^\"]*+\"',quote('NewLabel'));`
</pre>

*result = 'NewLabel';'NewLabel*'

## see also

-   [regex_match](regex_match "wikilink")
-   [regex_search](regex_search "wikilink")
-   [replace](replace "wikilink")