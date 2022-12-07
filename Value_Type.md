---
title: Value Type
permalink: /Value_Type/
---

A Value Type indicates the kind of values that can be stored in
parameters and attributes.

-   A unit determines a set of comparable values (= domain in the
    terminology of C.J. Date) and must be related to a specific Value
    Type.
-   A parameter stores one element value, for which the value type is
    determined by the values unit of the parameter.
-   An attribute is implemented as an array of elements of a specific
    value type. The value type of these elements is determined by the
    values unit of the attribute.The location of these elements is
    implicitly determined by their position in the array.The set of
    valid locations and the type of these location elements is
    determined by it's domain unit.

## examples of the usage of the [value type](/value_type "wikilink") [float32](/float32 "wikilink")

[`unit`](/unit "wikilink")<float32>`      meter             := `[`baseunit`](/BaseUnit "wikilink")` ('m', float32);`
[`parameter`](/parameter "wikilink")`<meter>   RealWagonLength   := 22[meter];`
[`parameter`](/parameter "wikilink")<float32>` MarklinHO         := `[`float32`](/float32 "wikilink")`(1.0 `[`/`](/div "wikilink")` 87.0);`
[`parameter`](/parameter "wikilink")<meter>`   ScaledWagonLength := MarklinHO `[`*`](/mul "wikilink")` RealWagonLength;`

### Available value types

<table>
<thead>
<tr class="header">
<th><p>Name</p></th>
<th><p>Description</p></th>
<th><p>Size</p></th>
<th><p>MinValue</p></th>
<th><p>MaxValue</p></th>
<th><p>MissingValue</p></th>
<th><p>CanBeDomainUnit</p></th>
<th><p>NumericGroup</p></th>
<th><p>SignedGroup</p></th>
<th><p>PointGroup</p></th>
<th><p>Suffix</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><a href="/bool" title="wikilink">bool</a></p></td>
<td><p>boolean</p></td>
<td><p>1 bit</p></td>
<td><p>false</p></td>
<td><p>true</p></td>
<td><p>n/a</p></td>
<td><p>X</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><a href="/uint2" title="wikilink">uint2</a></p></td>
<td><p>unsigned integer</p></td>
<td><p>2 bits</p></td>
<td><p>0</p></td>
<td><p>3</p></td>
<td><p>n/a</p></td>
<td><p>X</p></td>
<td></td>
<td></td>
<td></td>
<td><p>u2</p></td>
</tr>
<tr class="odd">
<td><p><a href="/uint4" title="wikilink">uint4</a></p></td>
<td><p>unsigned integer</p></td>
<td><p>4 bits</p></td>
<td><p>0</p></td>
<td><p>15</p></td>
<td><p>n/a</p></td>
<td><p>X</p></td>
<td></td>
<td></td>
<td></td>
<td><p>u4</p></td>
</tr>
<tr class="even">
<td><p><a href="/uint8" title="wikilink">uint8</a></p></td>
<td><p>unsigned integer</p></td>
<td><p>1 byte</p></td>
<td><p>0</p></td>
<td><p>0xFE ( 254 )</p></td>
<td><p>0xFF ( 255 )</p></td>
<td><p>X</p></td>
<td><p>X</p></td>
<td></td>
<td></td>
<td><p>b</p></td>
</tr>
<tr class="odd">
<td><p><a href="/uint16" title="wikilink">uint16</a></p></td>
<td><p>unsigned integer</p></td>
<td><p>2 bytes</p></td>
<td><p>0</p></td>
<td><p>0xFFFE ( 65534 )</p></td>
<td><p>0xFFFF ( 65535 )</p></td>
<td><p>X</p></td>
<td><p>X</p></td>
<td></td>
<td></td>
<td><p>w</p></td>
</tr>
<tr class="even">
<td><p><a href="/uint32" title="wikilink">uint32</a></p></td>
<td><p>unsigned integer</p></td>
<td><p>4 bytes</p></td>
<td><p>0</p></td>
<td><p>0xFFFFFFFE ( 4294967294 )</p></td>
<td><p>0xFFFFFFFF ( 4294967295 )</p></td>
<td><p>X</p></td>
<td><p>X</p></td>
<td></td>
<td></td>
<td><p>u</p></td>
</tr>
<tr class="odd">
<td><p><a href="/uint64" title="wikilink">uint64</a></p></td>
<td><p>unsigned long integer</p></td>
<td><p>8 bytes</p></td>
<td><p>0x0000000000000000</p></td>
<td><p>0xFFFFFFFFFFFFFFFE</p></td>
<td><p>0xFFFFFFFFFFFFFFFF</p></td>
<td><p>X</p></td>
<td><p>X</p></td>
<td><p>X</p></td>
<td></td>
<td><p>u64</p></td>
</tr>
<tr class="even">
<td><p><a href="/int8" title="wikilink">int8</a></p></td>
<td><p>signed integer</p></td>
<td><p>1 byte</p></td>
<td><p>0x81 ( -127 )</p></td>
<td><p>0x7F ( 127 )</p></td>
<td><p>0x80 ( -128 )</p></td>
<td><p>X</p></td>
<td><p>X</p></td>
<td><p>X</p></td>
<td></td>
<td><p>c</p></td>
</tr>
<tr class="odd">
<td><p><a href="/int16" title="wikilink">int16</a></p></td>
<td><p>signed integer</p></td>
<td><p>2 bytes</p></td>
<td><p>0x8001 ( -32767 )</p></td>
<td><p>0x7FFF ( 32767 )</p></td>
<td><p>0x8000 ( -32768 )</p></td>
<td><p>X</p></td>
<td><p>X</p></td>
<td><p>X</p></td>
<td></td>
<td><p>s</p></td>
</tr>
<tr class="even">
<td><p><a href="/int32" title="wikilink">int32</a></p></td>
<td><p>signed integer</p></td>
<td><p>4 bytes</p></td>
<td><p>-2147483647 (0x80000001)</p></td>
<td><p>2147483647 (0x7FFFFFFF)</p></td>
<td><p>-2147483648 (0x80000000)<br />
(-9999 before version 7.126)</p></td>
<td><p>X</p></td>
<td><p>X</p></td>
<td><p>X</p></td>
<td></td>
<td><p>i</p></td>
</tr>
<tr class="odd">
<td><p><a href="/int64" title="wikilink">int64</a></p></td>
<td><p>signed long integer</p></td>
<td><p>8 bytes</p></td>
<td><p>0x8000000000000001</p></td>
<td><p>0x7FFFFFFFFFFFFFFF</p></td>
<td><p>0x8000000000000000</p></td>
<td><p>X</p></td>
<td><p>X</p></td>
<td><p>X</p></td>
<td></td>
<td><p>i64</p></td>
</tr>
<tr class="even">
<td><p><a href="/float32" title="wikilink">float32</a></p></td>
<td><p>floating point</p></td>
<td><p>4 bytes</p></td>
<td><p>-3.4E+38 (7 digits)</p></td>
<td><p>3.4E+38 (7 digits)</p></td>
<td><p><a href="https://en.wikipedia.org/wiki/NaN#Quiet_NaN">QNaN</a> (-9999.0f before version 7.126)</p></td>
<td></td>
<td><p>X</p></td>
<td><p>X</p></td>
<td></td>
<td><p>f</p></td>
</tr>
<tr class="odd">
<td><p><a href="/float64" title="wikilink">float64</a></p></td>
<td><p>floating point</p></td>
<td><p>8 bytes</p></td>
<td><p>-1.7E+308 (15 digits)</p></td>
<td><p>1.7E+308 (15 digits)</p></td>
<td><p><a href="https://en.wikipedia.org/wiki/NaN#Quiet_NaN">QNaN</a> (-9999.0 before version 7.126)</p></td>
<td></td>
<td><p>X</p></td>
<td><p>X</p></td>
<td></td>
<td><p>d</p></td>
</tr>
<tr class="even">
<td><p><a href="/spoint" title="wikilink">spoint</a></p></td>
<td><p>two int16 coördinates (row, col)</p></td>
<td><p>4 bytes</p></td>
<td><p>(MinValue of int16)^2</p></td>
<td><p>(MaxValue of int16)^2</p></td>
<td><p>(MissingValue of int16)^2</p></td>
<td><p>X</p></td>
<td></td>
<td></td>
<td><p>X</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p><a href="/wpoint" title="wikilink">wpoint</a></p></td>
<td><p>two uint16 coördinates (row, col)</p></td>
<td><p>8 bytes</p></td>
<td><p>(MinValue of uint16)^2</p></td>
<td><p>(MaxValue of uint16)^2</p></td>
<td><p>(MissingValue of uint16)^2</p></td>
<td><p>X</p></td>
<td></td>
<td></td>
<td><p>X</p></td>
<td></td>
</tr>
<tr class="even">
<td><p><a href="/ipoint" title="wikilink">ipoint</a></p></td>
<td><p>two int32 coördinates (row, col)</p></td>
<td><p>8 bytes</p></td>
<td><p>(MinValue of int32)^2</p></td>
<td><p>(MaxValue of int32)^2</p></td>
<td><p>(MissingValue of int32)^2</p></td>
<td><p>X</p></td>
<td></td>
<td></td>
<td><p>X</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p><a href="/upoint" title="wikilink">upoint</a></p></td>
<td><p>two uint32 coördinates (row, col)</p></td>
<td><p>8 bytes</p></td>
<td><p>(MinValue of uint32)^2</p></td>
<td><p>(MaxValue of uint32)^2</p></td>
<td><p>(MissingValue of uint32)^2</p></td>
<td><p>X</p></td>
<td></td>
<td></td>
<td><p>X</p></td>
<td></td>
</tr>
<tr class="even">
<td><p><a href="/fpoint" title="wikilink">fpoint</a></p></td>
<td><p>two float32 coördinates (x, y)</p></td>
<td><p>8 bytes</p></td>
<td><p>(MinValue of Float32)^2</p></td>
<td><p>(MaxValue of Float32)^2</p></td>
<td><p>(MissingValue of Float32)^2</p></td>
<td></td>
<td></td>
<td></td>
<td><p>X</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p><a href="/dpoint" title="wikilink">dpoint</a></p></td>
<td><p>two float64 coördinates (x, y)</p></td>
<td><p>16 bytes</p></td>
<td><p>(MinValue of Float64)^2</p></td>
<td><p>(MaxValue of Float64)^2</p></td>
<td><p>(MissingValue of Float64)^2</p></td>
<td></td>
<td></td>
<td></td>
<td><p>X</p></td>
<td></td>
</tr>
<tr class="even">
<td><p><a href="/string" title="wikilink">string</a></p></td>
<td><p>sequence of chars</p></td>
<td><p>2*sizeof(UInt32)+n*sizeof(uint8)</p></td>
<td></td>
<td><p>0x255 0x255 0x255 0x255</p></td>
<td><p>'null'</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>