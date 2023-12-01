A Value Type indicates the kind of values that can be stored in parameters and attributes.

- A [[unit]] determines a set of comparable values (= domain in the terminology of C.J. Date) and must be related to a specific Value Type.
- A [[parameter]] stores one element value, for which the value type is determined by the [[values unit]] of the parameter.
- An [[attribute]] is implemented as an array of elements of a specific value type. The value type of these elements is determined by the values unit of the attribute. The location of these elements is implicitly determined by their position in the array. The set of valid locations and the type of these location elements is determined by it's [[domain unit]].

## examples of the usage of the value type float32
<pre>
1. unit&lt;float32&gt;      meter             := baseunit('m', &lt;float32&gt;);
2. parameter&lt;meter&gt;   RealWagonLength   := 22[meter];
3. parameter&lt;float32&gt; MarklinHO         := float32(1.0 / 87.0);
4. parameter&lt;meter&gt;   ScaledWagonLength := MarklinHO * RealWagonLength;
</pre>

### Available value types

| a|b |
|- |- |
| x|y |
<sup>Name</sup> | <sup>Description</sup> | <sup>Size</sup> | <sup>Min Value</sup> | <sup>Max Value</sup> | <sup>Missing Value</sup> | <sup>Can Be Domain Unit</sup> | <sup>Numeric Group</sup> | <sup>Signed Group</sup> | <sup>Point Group</sup> | <sup>Suffix</sup>
:-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :--
<sup>[[bool]]</sup> | <sup>boolean</sup> | <sup>1 bit</sup> | <sup>false</sup> | <sup>true</sup> | <sup>n/a</sup> | <sup>X</sup> |   |   |   |  
<sup>[[uint2]]</sup> | <sup>unsigned integer</sup> | <sup>2 bits</sup> | <sup>0</sup> | <sup>3</sup> | <sup>n/a</sup> | <sup>X</sup> |   |   |   | <sup>u2</sup>
<sup>[[uint4]]</sup> | <sup>unsigned integer</sup> | <sup>4 bits</sup> | <sup>0</sup> | <sup>15</sup> | <sup>n/a</sup> | <sup>X</sup> |   |   |   | <sup>u4</sup>
<sup>[[uint8]]</sup> | <sup>unsigned integer</sup> | <sup>1 byte</sup> | <sup>0</sup> | <sup>0xFE (254)</sup> | <sup>0xFF (255)</sup> | <sup>X</sup> | <sup>X</sup> |   |   | <sup>b</sup>
<sup>[[uint16]]</sup> | <sup>unsigned integer</sup> | <sup>2 bytes</sup> | <sup>0</sup> | <sup>0xFFFE (65534)</sup> | <sup>0xFFFF (65535)</sup> | <sup>X</sup> | <sup>X</sup> |   |   | <sup>w</sup>
<sup>[[uint32]]</sup> | <sup>unsigned integer</sup> | <sup>4 bytes</sup> | <sup>0</sup> | <sup>0xFFFFFFFE (4294967294)</sup> | <sup>0xFFFFFFFF (4294967295)</sup> | <sup>X</sup> | <sup>X</sup> |   |   | <sup>u</sup>
<sup>[[uint64]]</sup> | <sup>unsigned long integer</sup> | <sup>8 bytes</sup> | <sup>0x00000000 00000000</sup> | <sup>0xFFFFFFFF FFFFFFFE</sup> | <sup>0xFFFFFFFF FFFFFFFF</sup> | <sup>X</sup> | <sup>X</sup> | <sup>X</sup> |   | <sup>u64</sup>
<sup>[[int8]]</sup> | <sup>signed integer</sup> | <sup>1 byte</sup> | <sup>0x81 (-127)</sup> | <sup>0x7F (127)</sup> | <sup>0x80 (-128)</sup> | <sup>X</sup> | <sup>X</sup> | <sup>X</sup> |   | <sup>c</sup>
<sup>[[int16]]</sup> | <sup>signed integer</sup> | <sup>2 bytes</sup> | <sup>0x8001 (-32767)</sup> | <sup>0x7FFF (32767)</sup> | <sup>0x8000 (-32768)</sup> | <sup>X</sup> | <sup>X</sup> | <sup>X</sup> |   | <sup>s</sup>
<sup>[[int32]]</sup> | <sup>signed integer</sup> | <sup>4 bytes</sup> | <sup>-2147483647 (0x80000001)</sup> | <sup>2147483647 (0x7FFFFFFF)</sup> | <sup>-2147483648 (0x80000000)(-9999 before version 7.126)</sup> | <sup>X</sup> | <sup>X</sup> | <sup>X</sup> |   | <sup>i</sup>
<sup>[[int64]]</sup> | <sup>signed long integer</sup> | <sup>8 bytes</sup> | <sup>0x80000000 00000001</sup> | <sup>0x7FFFFFFF FFFFFFFF</sup> | <sup>0x80000000 00000000</sup> | <sup>X</sup> | <sup>X</sup> | <sup>X</sup> |   | <sup>i64</sup>
<sup>[[float32]]</sup> | <sup>floating point</sup> | <sup>4 bytes</sup> | <sup>-3.4E+38 (7 digits)</sup> | <sup>3.4E+38 (7 digits)</sup> | <sup>[QNaN](https://en.wikipedia.org/wiki/NaN#Quiet_NaN) (-9999.0f before version 7.126)</sup> |   | <sup>X</sup> | <sup>X</sup> |   | <sup>f</sup>
<sup>[[float64]]</sup> | <sup>floating point</sup> | <sup>8 bytes</sup> | <sup>-1.7E+308 (15 digits)</sup> | <sup>1.7E+308 (15 digits)</sup> | <sup>[QNaN](https://en.wikipedia.org/wiki/NaN#Quiet_NaN) (-9999.0 before version 7.126)</sup> |   | <sup>X</sup> | <sup>X</sup> |   | <sup>d</sup>
<sup>[[spoint]]</sup> | <sup>two int16 coördinates (row, col)</sup> | <sup>4 bytes</sup> | <sup>(MinValue of int16)^2</sup> | <sup>(MaxValue of int16)^2</sup> | <sup>(MissingValue of int16)^2</sup> | <sup>X</sup> |   |   | <sup>X</sup> |  
<sup>[[wpoint]]</sup> | <sup>two uint16 coördinates (row, col)</sup> | <sup>8 bytes</sup> | <sup>(MinValue of uint16)^2</sup> | <sup>(MaxValue of uint16)^2</sup> | <sup>(MissingValue of uint16)^2</sup> | <sup>X</sup> |   |   | <sup>X</sup> |  
<sup>[[ipoint]]</sup> | <sup>two int32 coördinates (row, col)</sup> | <sup>8 bytes</sup> | <sup>(MinValue of int32)^2</sup> | <sup>(MaxValue of int32)^2</sup> | <sup>(MissingValue of int32)^2</sup> | <sup>X</sup> |   |   | <sup>X</sup> |  
<sup>[[upoint]]</sup> | <sup>two uint32 coördinates (row, col)</sup> | <sup>8 bytes</sup> | <sup>(MinValue of uint32)^2</sup> | <sup>(MaxValue of uint32)^2</sup> | <sup>(MissingValue of uint32)^2</sup> | <sup>X</sup> |   |   | <sup>X</sup> |  
<sup>[[fpoint]]</sup> | <sup>two float32 coördinates (x, y)</sup> | <sup>8 bytes</sup> | <sup>(MinValue of Float32)^2</sup> | <sup>(MaxValue of Float32)^2</sup> | <sup>(MissingValue of Float32)^2</sup> |   |   |   | <sup>X</sup> |  
<sup>[[dpoint]]</sup> | <sup>two float64 coördinates (x, y)</sup> | <sup>16 bytes</sup> | <sup>(MinValue of Float64)^2</sup> | <sup>(MaxValue of Float64)^2</sup> | <sup>(MissingValue of Float64)^2</sup> |   |   |   | <sup>X</sup> |  
<sup>[[string]]</sup> | <sup>sequence of chars</sup> | <sup>2*sizeof(UInt32) + n*sizeof(uint8)</sup> |   | <sup>0x255 0x255 0x255 0x255</sup> | <sup>'null'</sup> |   |   |   |  