String [[functions|Operators and functions]] operate on [[data items|data item]] with a string [[value type]] like [[left]] or [[strcount]].

-   [[+(concatenation)|concatenation]] - *combine two or more string values*
-   [[concat]] - *combine the values of any number of data items into one string per element, with a null value written as nothing*
-   [[strlen (string length)|strlen]] - *get the amount of characters in a string value*
-   [[strlen64]] - *same as strlen, but return the value as a uint64 value*
-   [[substr (sub string)|substr]] - *extract a part of a string value*
-   [[left]] - *extract a part of string value starting from the left*
-   [[right]] - *extract a part of a string value starting from the right*
-   [[strpos (string position)|strpos]] - *get the first character position of a specific character*
-   [[strrpos (string right position)|strrpos]] - *get the first character position of a specific character, starting from the right*
-   [[strcount (string count)|strcount]] - *count the number of occurrences of a substring in a string value*
-   [[sort_str (sort string)|sort_str]] - *sort string values in ascending order*

<!-- -->

-   [[quote]] - *add single quotes around a string value*
-   [[unquote]] - *remove single quotes from a string value*
-   [[dquote]] - *add double quotes around a string value*
-   [[undquote]] - *remove double quotes from a string value*

<!-- -->

-   [[UpperCase]] - *convert a string value to uppercases*
-   [[LowerCase]] - *convert a string value to lowercases*
-   [[replace]] - *replace a substring within a string value*
-   [[replace_value]] - *replace a string value with a string value that fully matches*
-   [[repeat]] - *repeat a string value a specific number of times*
-   [[trim]] - *remove spaces before and after non-space characters in a string value*
-   [[ltrim (left trim)|ltrim]] - *remove spaces from the left until non-space characters in a string value*
-   [[rtrim (right trim)|rtrim]] - *remove spaces from the right until non-space characters in a string value*

<!-- -->

-   [[asList]] - *aggregates string values to a new string data item with a configurable character separator*
-   [[concat_table]] - *gives the text of asList(concat(...), separator) without first building an attribute with the text of every row*
-   [[asUniqueList]] - *aggregates the unique string values to a new string data item with a configurable character separator*
-   [[asExprList]] - *aggregates string values to a new string data item, semicolon delimited and single quoted*
- asExprList_with_null - *is the [[asExprList]] variant that includes null values, written as the null expression of their value type, such as `null_i`*
-   [[asItemList]] - *aggregates string values to a new string data item, comma delimited*
- asItemList_with_null - *is the [[asItemList]] variant that includes null values, written as `null_str`*
-   [[asDataString]] - *aggregates string values to a new string parameter, comma delimited and single quoted*

<!-- -->

-   [[expand]] - *expand a placeholder*
-   [[do]] - *expand a placeholder after the first argument has been calculated; nested, it runs independent calculations side by side*
-   [[from_utf]] - *convert a UTF-8 formatted string to ASCII characters*
-   [[to_utf]] - *convert a string from system encoding to UTF-8*
-   [[AsItemName]] - *converts a string to a valid GeoDMS [[tree item name]]*

<!-- -->

-   [[UrlEncode]] - *encode strings for safe use in URLs*
-   [[UrlDecode]] - *decode URL-encoded strings*
-   [[HtmlEncode]] - *encode strings for safe use in HTML*
-   [[HtmlDecode]] - *decode HTML-encoded strings*

<!-- -->
-  [[split_piped_string]] - *split strings by pipe character*
-  [[split_multi_linestring]]

