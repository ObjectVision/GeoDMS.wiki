*[[Relational functions]] select_afew*

## syntax

- select_afew(*tree_item*, *condition*)

## definition

select_afew(*condition*) results in a **new [[domain unit]] with a [[relation]] to the entries of the domain unit of the *condition* [[argument]]**, for which the values of the *condition* [[argument]] are true. **Additionally, all [[subitems|subitem]] from the *tree_item* argument with the same domain unit as the *condition* become subitems of the resulting select_afew [[unit]]** and with this resulting unit as new domain unit.        

The resulting [[value type]] of the domain unit is derived from the domain unit of the *condition* argument:
- uint32 for conditions with uint32, boolean, spoint or wpoint [[value type]]
- uint8 for conditions with uint8 value type
- uint16 for conditions with uint16 value type
- uint64 for conditions with uint64, ipoint or upoint value type

The explicit *select_afew_uint32*, *select_afew_uint16* and *select_afew_uint8* functions can be used in the same manner as the select_afew function, to create a new domain unit with the explicit value type.

## description

The select_afew function generates a [[subitem]], named *org_rel*. This [[data item]] contains the [[relation]] towards the domain unit of the *condition* argument.

The *org_rel* [[data item]] can be used in a [[lookup]] function to relate [[attributes|attribute]] to the new domain unit, see the example.

## applies to

- *condition* must be a boolean attribute or [[subexpression]] resulting in boolean values.

## example

<pre>
unit<uint32> City: StorageName = "city.csv", StorageType = "gdal.vect", StoragReadOnly = "True"
{
   attribute&lt;string&gt; name
   attribute&lt;uint32&gt; RegionCode;
}

unit&lt;uint32&gt; ZHCities := <B>select_afew(</B>City/RegionCode == 200<B>)</B>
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

| ZHCities/nr_OrgEntity | ZHCities/name |
|----------------------:|--------------:|
| 1                     | Rotterdam     |
| 3                     | Den Haag      |

*domain <B>ZHCities</B>, nr of rows = 2*

## example, selecting all attributes

For this purpose we advice the new [[Select_afew]] or [[Select_many]] functions.

## see also

- [[select_unit]]
- [[select_data]]