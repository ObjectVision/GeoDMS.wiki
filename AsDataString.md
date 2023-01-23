*[[String functions]] AsDataString*

## syntax

- AsDataString(*string_dataitem*)

## definition

- AsDataString(*string_dataitem*) results in a string [[parameter]] with **all values** of *string_dataitem*, **comma delimited** and **single quoted**.

## applies to

- [[data item]] *string_dataitem* with string [[value type]]

## example

<pre>
parameter&lt;string&gt; CityListParam := <B>AsDataString(</B>City/Name<B>)</B>;  
<I> result = 'Groningen,Delfzijl,Winschoten,Leeuwarden,Dokkum,Bolsward,Emmen,Assen,Hoogeveen'</I>
</pre>

| City/Name    | City/RegionNr |
|--------------|--------------:|
| 'Groningen'  | 0             |
| 'Delfzijl'   | 0             |
| 'Winschoten' | 0             |
| 'Leeuwarden' | 1             |
| 'Dokkum'     | 1             |
| 'Bolsward'   | 1             |
| 'Emmen'      | 2             |
| 'Assen'      | 2             |
| 'Hoogeveen'  | 2             |

*domain City, nr of rows = 9*

## see also

- [[AsList]]
- [[AsExprList]]
- [[AsItemList]]