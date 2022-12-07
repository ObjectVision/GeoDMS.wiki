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

`<table>`
`<thead>`
`<tr class="header">`
`<th>Name</th>`
`<th>Description</th>`
`<th>Size</th>`
`<th>MinValue</th>`
`<th>MaxValue</th>`
`<th>MissingValue</th>`
`<th>CanBeDomainUnit</th>`
`<th>NumericGroup</th>`
`<th>SignedGroup</th>`
`<th>PointGroup</th>`
`<th>Suffix</th>`
`</tr>`
`</thead>`
`<tbody>`
`<tr class="odd">`
`<td><a href="/bool" title="wikilink">bool</a></td>`
`<td>boolean</td>`
`<td>1 bit</td>`
`<td>false</td>`
`<td>true</td>`
`<td>n/a</td>`
`<td>X</td>`
`<td></td>`
`<td></td>`
`<td></td>`
`<td></td>`
`</tr>`
`<tr class="even">`
`<td><a href="/uint2" title="wikilink">uint2</a></td>`
`<td>unsigned integer</td>`
`<td>2 bits</td>`
`<td>0</td>`
`<td>3</td>`
`<td>n/a</td>`
`<td>X</td>`
`<td></td>`
`<td></td>`
`<td></td>`
`<td>u2</td>`
`</tr>`
`<tr class="odd">`
`<td><a href="/uint4" title="wikilink">uint4</a></td>`
`<td>unsigned integer</td>`
`<td>4 bits</td>`
`<td>0</td>`
`<td>15</td>`
`<td>n/a</td>`
`<td>X</td>`
`<td></td>`
`<td></td>`
`<td></td>`
`<td>u4</td>`
`</tr>`
`<tr class="even">`
`<td><a href="/uint8" title="wikilink">uint8</a></td>`
`<td>unsigned integer</td>`
`<td>1 byte</td>`
`<td>0</td>`
`<td>0xFE ( 254 )</td>`
`<td>0xFF ( 255 )</td>`
`<td>X</td>`
`<td>X</td>`
`<td></td>`
`<td></td>`
`<td>b</td>`
`</tr>`
`<tr class="odd">`
`<td><a href="/uint16" title="wikilink">uint16</a></td>`
`<td>unsigned integer</td>`
`<td>2 bytes</td>`
`<td>0</td>`
`<td>0xFFFE ( 65534 )</td>`
`<td>0xFFFF ( 65535 )</td>`
`<td>X</td>`
`<td>X</td>`
`<td></td>`
`<td></td>`
`<td>w</td>`
`</tr>`
`<tr class="even">`
`<td><a href="/uint32" title="wikilink">uint32</a></td>`
`<td>unsigned integer</td>`
`<td>4 bytes</td>`
`<td>0</td>`
`<td>0xFFFFFFFE ( 4294967294 )</td>`
`<td>0xFFFFFFFF ( 4294967295 )</td>`
`<td>X</td>`
`<td>X</td>`
`<td></td>`
`<td></td>`
`<td>u</td>`
`</tr>`
`<tr class="odd">`
`<td><a href="/uint64" title="wikilink">uint64</a></td>`
`<td>unsigned long integer</td>`
`<td>8 bytes</td>`
`<td>0x0000000000000000</td>`
`<td>0xFFFFFFFFFFFFFFFE</td>`
`<td>0xFFFFFFFFFFFFFFFF</td>`
`<td>X</td>`
`<td>X</td>`
`<td>X</td>`
`<td></td>`
`<td>u64</td>`
`</tr>`
`<tr class="even">`
`<td><a href="/int8" title="wikilink">int8</a></td>`
`<td>signed integer</td>`
`<td>1 byte</td>`
`<td>0x81 ( -127 )</td>`
`<td>0x7F ( 127 )</td>`
`<td>0x80 ( -128 )</td>`
`<td>X</td>`
`<td>X</td>`
`<td>X</td>`
`<td></td>`
`<td>c</td>`
`</tr>`
`<tr class="odd">`
`<td><a href="/int16" title="wikilink">int16</a></td>`
`<td>signed integer</td>`
`<td>2 bytes</td>`
`<td>0x8001 ( -32767 )</td>`
`<td>0x7FFF ( 32767 )</td>`
`<td>0x8000 ( -32768 )</td>`
`<td>X</td>`
`<td>X</td>`
`<td>X</td>`
`<td></td>`
`<td>s</td>`
`</tr>`
`<tr class="even">`
`<td><a href="/int32" title="wikilink">int32</a></td>`
`<td>signed integer</td>`
`<td>4 bytes</td>`
`<td>-2147483647 (0x80000001)</td>`
`<td>2147483647 (0x7FFFFFFF)</td>`
`<td>-2147483648 (0x80000000)<br />`
`(-9999 before version 7.126)</td>`
`<td>X</td>`
`<td>X</td>`
`<td>X</td>`
`<td></td>`
`<td>i</td>`
`</tr>`
`<tr class="odd">`
`<td><a href="/int64" title="wikilink">int64</a></td>`
`<td>signed long integer</td>`
`<td>8 bytes</td>`
`<td>0x8000000000000001</td>`
`<td>0x7FFFFFFFFFFFFFFF</td>`
`<td>0x8000000000000000</td>`
`<td>X</td>`
`<td>X</td>`
`<td>X</td>`
`<td></td>`
`<td>i64</td>`
`</tr>`
`<tr class="even">`
`<td><a href="/float32" title="wikilink">float32</a></td>`
`<td>floating point</td>`
`<td>4 bytes</td>`
`<td>-3.4E+38 (7 digits)</td>`
`<td>3.4E+38 (7 digits)</td>`
`<td><a href="https://en.wikipedia.org/wiki/NaN#Quiet_NaN">QNaN</a> (-9999.0f before version 7.126)</td>`
`<td></td>`
`<td>X</td>`
`<td>X</td>`
`<td></td>`
`<td>f</td>`
`</tr>`
`<tr class="odd">`
`<td><a href="/float64" title="wikilink">float64</a></td>`
`<td>floating point</td>`
`<td>8 bytes</td>`
`<td>-1.7E+308 (15 digits)</td>`
`<td>1.7E+308 (15 digits)</td>`
`<td><a href="https://en.wikipedia.org/wiki/NaN#Quiet_NaN">QNaN</a> (-9999.0 before version 7.126)</td>`
`<td></td>`
`<td>X</td>`
`<td>X</td>`
`<td></td>`
`<td>d</td>`
`</tr>`
`<tr class="even">`
`<td><a href="/spoint" title="wikilink">spoint</a></td>`
`<td>two int16 coördinates (row, col)</td>`
`<td>4 bytes</td>`
`<td>(MinValue of int16)^2</td>`
`<td>(MaxValue of int16)^2</td>`
`<td>(MissingValue of int16)^2</td>`
`<td>X</td>`
`<td></td>`
`<td></td>`
`<td>X</td>`
`<td></td>`
`</tr>`
`<tr class="odd">`
`<td><a href="/wpoint" title="wikilink">wpoint</a></td>`
`<td>two uint16 coördinates (row, col)</td>`
`<td>8 bytes</td>`
`<td>(MinValue of uint16)^2</td>`
`<td>(MaxValue of uint16)^2</td>`
`<td>(MissingValue of uint16)^2</td>`
`<td>X</td>`
`<td></td>`
`<td></td>`
`<td>X</td>`
`<td></td>`
`</tr>`
`<tr class="even">`
`<td><a href="/ipoint" title="wikilink">ipoint</a></td>`
`<td>two int32 coördinates (row, col)</td>`
`<td>8 bytes</td>`
`<td>(MinValue of int32)^2</td>`
`<td>(MaxValue of int32)^2</td>`
`<td>(MissingValue of int32)^2</td>`
`<td>X</td>`
`<td></td>`
`<td></td>`
`<td>X</td>`
`<td></td>`
`</tr>`
`<tr class="odd">`
`<td><a href="/upoint" title="wikilink">upoint</a></td>`
`<td>two uint32 coördinates (row, col)</td>`
`<td>8 bytes</td>`
`<td>(MinValue of uint32)^2</td>`
`<td>(MaxValue of uint32)^2</td>`
`<td>(MissingValue of uint32)^2</td>`
`<td>X</td>`
`<td></td>`
`<td></td>`
`<td>X</td>`
`<td></td>`
`</tr>`
`<tr class="even">`
`<td><a href="/fpoint" title="wikilink">fpoint</a></td>`
`<td>two float32 coördinates (x, y)</td>`
`<td>8 bytes</td>`
`<td>(MinValue of Float32)^2</td>`
`<td>(MaxValue of Float32)^2</td>`
`<td>(MissingValue of Float32)^2</td>`
`<td></td>`
`<td></td>`
`<td></td>`
`<td>X</td>`
`<td></td>`
`</tr>`
`<tr class="odd">`
`<td><a href="/dpoint" title="wikilink">dpoint</a></td>`
`<td>two float64 coördinates (x, y)</td>`
`<td>16 bytes</td>`
`<td>(MinValue of Float64)^2</td>`
`<td>(MaxValue of Float64)^2</td>`
`<td>(MissingValue of Float64)^2</td>`
`<td></td>`
`<td></td>`
`<td></td>`
`<td>X</td>`
`<td></td>`
`</tr>`
`<tr class="even">`
`<td><a href="/string" title="wikilink">string</a></td>`
`<td>sequence of chars</td>`
`<td>2*sizeof(UInt32)+n*sizeof(uint8)</td>`
`<td></td>`
`<td>0x255 0x255 0x255 0x255</td>`
`<td>'null'</td>`
`<td></td>`
`<td></td>`
`<td></td>`
`<td></td>`
`<td></td>`
`</tr>`
`</tbody>`
`</table>`