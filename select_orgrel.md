*[[Relational functions]] select_orgrel*

## syntax

- select_orgrel(*condition*)

## definition

select_orgrel(*condition*) results in a new [[domain unit]] with a [[relation]] to the entries of the domain unit of the condition, for which the values of the *condition* [[argument]] are true.

The resulting [[value type]] of the domain unit is derived from the domain unit of the *condition* argument:

- uint32 for conditions with uint32, boolean, spoint or wpoint value type
- uint8 for conditions with uint8 value type
- uint16 for conditions with uint16 value type
- uint64 for conditions with uint64, ipoint or upoint value type

## description

The select_orgrel function generates a [[subitem]], named *org_rel*. This [[data item]] contains the relation towards the domain unit of the *condition*  argument.

The *org_rel* data item can be used in a [[lookup]] function to relate [[attributes|attribute]] to the new domain unit, see the example.

## applies to

- *condition* must be a boolean attribute or [[subexpression]] resulting in boolean values.

## since version

8.044

## selecting all attributes of a table

The select_orgrel function results in a new domain unit. Attributes for this new domain need to be configured explicitly, see the example.

## example
<pre>
unit&lt;uint32&gt; ZHCities := <B>select_orgrel(</B>City/RegionCode == 200<B>)</B>
{
   attribute&lt;string&gt; name := org_rel -> Name;
}
</pre>

| City/RegionCode | City/Name |
|----------------:|-----------|
| 100             | Amsterdam |
| 200             | Rotterdam |
| 300             | Utrecht   |
| 200             | Den Haag  |
| 400             | Eindhoven |
| null            | Haarlem   |
| 400             | Tilburg   |

*domain City, nr of rows = 7*

| ZHCities/org_rel | ZHCities/name |
|-----------------:|---------------|
| 1                | Rotterdam     |
| 3                | Den Haag      |

*domain **ZHCities**, nr of rows = 2*

## see also

- [[select_unit]]
- [[select_data]]