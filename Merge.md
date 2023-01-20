*[[Relational functions]] merge*

## syntax

- merge(*option*,*valuesunit*, *option1values*, .. , *optionnvalues*)

## definition

merge(*option*, *valuesunit*, *option1values*, .. , *optionnvalues*) results in a [[data item]] with the [[domain unit]] of data items:

- *option*, *option1values*, .. , *optionnvalues* and as
- *[[valuesunit]]* the second [[argument]]: *valuesunit*.

The resulting values are the one of the values of the set:
*option1values*, .. , *optionnvalues*.

The first argument (*option*) indicates from which *optionvalue* [[attribute]] the values are selected. So an option of 0 means the values are selected from the option1values attribute and an option of 2 means they are selected from the option3values attribute.

## applies to

- [[data items|data item]] with Numeric or value types

## conditions

1.  option attribute with uint8 [[value type]] 
2.  domain units of all data items must match or be [[void]].
3.  all *optionvalues* arguments must have matching:
    - value type
    - [[metric]]

## since version

7.184

## example
<pre>
unit&lt;float32&gt;  eur;
attribute&lt;eur&gt; TransportCosts (ADomain) := <B>merge(</B>TransportOption, eur, car, public, bike<B>)</B>;
</pre>

Transport<BR>Option|car(eur),<BR>sequencenr: 0|public(eur),<BR>sequencenr: 1|bike(eur),<BR>sequencenr: 2|**Transport Costs**|
|-----------------:|-------------------------:|----------------------------:|--------------------------:|------------------:|
|0                 |18                        |15                           |12                         |**18**             |
|2                 |28                        |25                           |22                         |**22**             |
|1                 |38                        |35                           |32                         |**35**             |
|null              |48                        |45                           |42                         |**null**           |
|1                 |58                        |55                           |52                         |**55**             |

<table>
<tbody>
<tr class="odd">
<td><p>Transport<br />
Option</p></td>
<td><p>car(eur),<br />
sequencenr: 0</p></td>
<td><p>public(eur),<br />
sequencenr: 1</p></td>
<td><p>bike(eur),<br />
sequencenr: 2</p></td>
<td></td>
<td><p><strong>Transport<br />
Costs</strong></p></td>
</tr>
<tr class="even">
<td><p>0</p></td>
<td><p>18</p></td>
<td><p>15</p></td>
<td><p>12</p></td>
<td><p><strong>18</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>2</p></td>
<td><p>28</p></td>
<td><p>25</p></td>
<td><p>22</p></td>
<td><p><strong>22</strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>1</p></td>
<td><p>38</p></td>
<td><p>35</p></td>
<td><p>32</p></td>
<td><p><strong>35</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>null</p></td>
<td><p>48</p></td>
<td><p>45</p></td>
<td><p>42</p></td>
<td><p><strong>null</strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>1</p></td>
<td><p>58</p></td>
<td><p>55</p></td>
<td><p>52</p></td>
<td><p><strong>55</strong></p></td>
<td></td>
</tr>
</tbody>
</table>

*ADomain, nr of rows = 5*

## See Also

- [[Raster merge]]