*[[Relational functions]] select_unit*

<pre>
Starting form version 8.6.0, we advice to use the select_afew or select_many functions 
in stead of the select_unit function, as it is easier to configure new attributes for the resulting domain.

In the future the select_unit function becomes obsolete.
</pre>

## syntax

- select_unit(*condition*)

## definition

Like the [[subset]] function, the select_unit(*condition*) function results in a new [[uint32]] [[domain unit]] for which the values of the *condition* [[argument|argument]] are true.

The difference with the subset function is that the select_unit does <b>not</b> result in a generated subitem (*nr_OrgEntity* for subset).

This makes the select_unit function useful to apply on large domain units for which the *nr_OrgEntity* item could use a substantial amount of memory.

## description

Use the [[select_data]] function to relate [[attributes|attribute]] to the new domain unit, see the example.

## applies to

- *condition* must be a boolean attribute or [[subexpression]] resulting in boolean values.

## since version

7.305

## example

<pre>
unit&lt;uint32&gt; ZHCities := <B>select_unit(</B>City/RegionCode == 200<B>)</B>
{
   attribute&lt;string&gt; name := select_data(., City/RegionCode == 200, City/Name);
}
</pre>

| City/RegionCode | City/Name |
|----------------:|----------:|
| 100             | Amsterdam |
| 200             | Rotterdam |
| 300             | Utrecht   |
| 200             | Den Haag  |
| 400             | Eindhoven |
| null            | Haarlem   |
| 400             | Tilburg   |

*domain City, nr of rows = 7*

| **ZHCities/name** |
|------------------:|
| **Rotterdam**     |
| **Den Haag**      |

*domain <B>ZHCities</B>, nr of rows = 2*

## see also

- [[subset]]
- [[select_data]]